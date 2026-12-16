# Design: WiZ driver (WiZ 6" 14 W colour downlights)

> Status: **plan, nothing built.** Written 2026-12-16 for the room renovation: the two BARDI bulbs leave the room and
> WiZ 6" 14 W colour downlights (Philips/Signify) replace them. The planned power strip stays Tuya.
> Context: [architecture.md](architecture.md) · [groups-and-scenes.md](groups-and-scenes.md)

## 0. The recommendation in one paragraph

Add WiZ as a **second transport behind one seam**, not as a second app path. The seam sits exactly where
`HomeRuntime` touches Tuya today: the socket (`TuyaDevice`) and the DP codec (`LightProfile`). Turn those two into
interfaces (`DeviceLink` and `LightDialect`), make the existing Tuya classes the first implementations without
changing their behaviour, then add a `wiz-lan` module and a WiZ implementation of both. Everything above the seam
(groups, scenes, keep-ratio brightness, tiles, shortcuts, the whole Compose UI) keeps speaking `LightCommand` and
`LightState` and needs almost no change.

**Why this is the best course:** the app already has one clean abstraction, `LightCommand`/`LightState`, and every
feature is built on it. The only Tuya-shaped code is one class pair inside `HomeRuntime`. Cutting there touches the
fewest lines, lets the 20+ existing Tuya tests act as the safety net for the refactor, and keeps the power strip
(Tuya) and the downlights (WiZ) in the same groups and scenes. The alternatives are worse: a separate `WizRuntime`
next to `HomeRuntime` would duplicate the group fan-out, optimistic state and preview throttling, and groups mixing
brands would need two code paths; driving WiZ through a cloud or Home Assistant would break the "local, no server in
v1" decision (architecture §2.1).

## 1. How the Tuya path flows today

```
UI (LightScreen, SceneEditor, tiles)
  │  LightCommand (Power / Brightness / White / Colour / Look / Restore)
  ▼
HomeController            groups → per-lamp commands, keep-ratio brightness, scenes, config
  │  Map<lampId, LightCommand>
  ▼
HomeRuntime.apply / preview
  │  LightProfile.dpsFor(command, current)  →  {"20":true,"21":"colour","24":"007803e803e8"}
  ▼
DeviceSession (one per lamp)   optimistic "expected" DPs, push merge, reconnect loop, preview throttle (160 ms)
  │
  ▼
TuyaDevice (tuya-lan)    TCP 6668, 3.5 handshake, AES-GCM frames, heartbeats, pushes on `updates`
```

What is Tuya-specific, file by file:

| Place | Tuya assumption | What happens to it |
|---|---|---|
| `core/Light.kt` `LightState` | scales are Tuya's (white level 10–1000, temp 0–1000, HSV 0–1000) | stays: it becomes the **app's** scale; the WiZ dialect converts to and from it |
| `core/Light.kt` `LightProfile` | DP numbers, DP 26 countdown, DP 28 live preview | becomes `TuyaDialect implements LightDialect` (rename only) |
| `core/home/HomeRuntime.kt` `DeviceEndpoint` | `localKey`, port 6668 | becomes a sealed type: `Tuya(...)` and `Wiz(...)` |
| `HomeRuntime(connect: (DeviceEndpoint) -> TuyaDevice)` | one factory returning `TuyaDevice` | becomes `drivers: (DeviceEndpoint) -> DeviceDriver` (link + dialect) |
| `DeviceSession` | holds `TuyaDevice`, waits on `TuyaDevice.State.DISCONNECTED`, strips `profile.live` from stored DPs | holds a `DeviceLink`; waits on `link.connected == false`; strips `dialect.previewOnlyKeys` |
| `HomeController.buildState` | lights = `category == "dj"`; a lamp with no openable key is `KEY_UNREADABLE` | lights = `kind == LIGHT`; a WiZ lamp without a signing key is fine |
| `HomeConfig.DeviceConfig` | `sealedKey` required, `port = 6668`, `version = "3.5"` | gains `platform` (default `"tuya"`) and `mac`; `sealedKey` optional for WiZ |
| `DeviceImport` | Tuya devices file only | WiZ lamps are added by **discovery or IP**, not by file (§5) |

The good news: `DeviceSession` already works on a generic `Map<String, Any?>` of "fields", merges pushes by key,
and protects just-sent keys from stale pushes for 800 ms. A WiZ lamp's state is also a flat JSON object
(`{"state":true,"dimming":60,"temp":2700}`), so that machinery carries over unchanged if the WiZ dialect uses WiZ's
own field names as the keys.

## 2. The WiZ local protocol

Sources: **pywizlight** (`sbidy/pywizlight`, read at commit `19e607a`, 2026-11-04; the library Home Assistant's WiZ
integration uses), the **WiZ FAQ** on local communication, and the **Home Assistant** and **openHAB** WiZ docs.
WiZ publishes no protocol spec, so everything below is "what the well-known implementations do"; §6 stage 0 checks
it against your actual downlights before any code is written.

### 2.1 Transport

- **UDP, port 38899** on the lamp, **plain JSON**, one request per datagram (pywizlight `bulb.py` `PORT = 38899`).
  No connection, no handshake, no encryption by default.
- Request `{"method":"getPilot","params":{}}` → reply `{"method":"getPilot","env":"pro","result":{...}}`.
- Replies are matched **by method name** (pywizlight ignores a reply whose method differs: a late answer to a retry).
- UDP drops packets, so pywizlight **re-sends** the same datagram at 0, 0.75, 2.25, 5.25, 8.25, 11.25 s until a reply
  comes, and gives up after 13 s. That is right for Home Assistant and far too slow for a slider; §4.3 has our timings.
- An error reply is `{"error":{"code":...}}`. `-32601` = method not found (older firmware).

### 2.2 Methods we need

| Method | Use | Notes |
|---|---|---|
| `getPilot` | read state | `state`, `dimming` (10–100, or the model's `minDimLevel`), `temp` (kelvin) **or** `r,g,b` (0–255) + `c`,`w` (0–255) **or** `sceneId` (+`speed`), `mac`, `rssi`, `src` |
| `setPilot` | change state | same field names; only the fields you send change. `{"state":false}` switches off |
| `getSystemConfig` | identify | `mac`, `moduleName` (e.g. `ESP01_SHRGB1C_31`), `fwVersion`, `typeId`. `RGB` in the module name = colour lamp |
| `getModelConfig` | capabilities (fw > 1.22) | `cctRange` (e.g. `[2200,2700,6500,6500]`), `nowc` (number of white channels), `wcr`, `minDimLevel` |
| `registration` | ask for pushes | `{"method":"registration","params":{"phoneIp":"<our ip>","register":true,"phoneMac":"<12 hex>"}}` |
| (push) `syncPilot` | state pushes | sent by the lamp **to port 38900** of the registered phone, on every change and every ~5 s (openHAB docs); pywizlight re-registers every 20 s |
| (push) `firstBeat` | lamp just joined Wi-Fi | to port 38900; carries the `mac`. Useful to heal a changed IP at once |

### 2.3 Discovery

Broadcast `{"method":"registration","params":{"phoneMac":"AAAAAAAAAAAA","register":false,"phoneIp":"1.2.3.4","id":"1"}}`
to `255.255.255.255:38899` once a second for ~5 s; every WiZ lamp answers with its `mac` (pywizlight
`discovery.py`). The **MAC is the stable id**; the IP is just where the lamp is right now. openHAB re-finds lamps whose
IP changed by MAC once an hour.

### 2.4 Security: the setting in the WiZ app, and signed requests

- The WiZ app has a **local communication** switch under *Settings → (current home) → Security*. It is **on by default**
  (WiZ FAQ). Off = the lamps ignore every local UDP message and bardisucks cannot work at all.
- Newer app versions split it into **"Allow all controls"** and **"Only verified controls"** (Home Assistant docs; WiZ
  FAQ: "Only verified controls" answers only a third-party integration "provided with the home security key").
- **Newer firmware signs everything.** Replies carry `"env":"pro"` and an `hmac`. Reads still work unsigned, but an
  unsigned `setPilot` fails with `-32602`, a wrong signature with `-32605` (pywizlight README, tested on an
  `ESP25_SHORGB_01` strip on fw 1.39.0, merged 2026-11-04).
  - The key is the home's `udp_signing_key` (32 hex chars, one per home), from the WiZ app's **export for local
    integration** (a JSON file).
  - Signed request: add `sigTs` (unix seconds) to `params`, then `hmac` = base64(HMAC-SHA256(key, compact JSON of
    `params`)), and send `{"method":..., "env":"pro", "params":{...,"sigTs":...}, "hmac":"..."}`.
  - The lamp rejects a `sigTs` more than about a minute old, so the phone's clock must be right (it is, with network time).
  - The signed bytes must be exactly the bytes sent, so build `params` once as a `JsonObject` (insertion-ordered),
    encode it once, sign that string, and embed the same object.
- Not known yet: whether "Allow all controls" makes a 1.39+ lamp accept unsigned `setPilot` again. Stage 0 tests it.
  New downlights bought in December 2026 will very likely ship with this newer firmware, so **plan for signing**.

### 2.5 What your downlight supports (to confirm in stage 0)

Expected for a WiZ colour downlight: module name with `RGB` (colour + tunable white), a `cctRange` around 2200–6500 K,
`nowc` of 1 or 2 (one warm-ish white channel, or separate cold and warm), dimming 10–100. Effects are WiZ's built-in
`sceneId`s (Ocean, Fireplace, Party… 1–36, plus 1000 Rhythm). **No on-device countdown** is exposed over the local
API (pywizlight and openHAB have none), which matters for scene off-timers (§7).

## 3. Mapping WiZ to the app's model

The app's scales stay the reference (`LightState`). The WiZ dialect converts both ways.

| App (`LightState` / `LightCommand`) | WiZ `setPilot` / `getPilot` | Rule |
|---|---|---|
| `on` | `state` | direct |
| brightness 1–100 | `dimming` | `max(minDimLevel, percent)`; read back as-is. `whiteLevel`/`colour.v` are filled from it so `LightState.brightness` stays one number |
| white tone 0–100 (0 = warmest) | `temp` (K) | `K = kMin + p × (kMax − kMin) / 100` with `kMin/kMax` from `cctRange`; inverse on read; round to 50 K |
| hue 0–360, sat 0–100 | `r,g,b` (+`w`/`c`) | HSV→RGB at full value (brightness travels in `dimming`). Below 100 % saturation, mix in the warm channel the way pywizlight's `hs2rgbcw` does, so pastels look like pastels, not dim colours |
| mode WHITE / COLOUR | `temp` present / `r,g,b` present | on read: `sceneId > 0` → SCENE, `r/g/b` → COLOUR, else WHITE |
| mode SCENE (effect running) | `sceneId` (+`speed`) | read-only in v1, same as today ("effect running" label) |
| live preview while dragging | normal `setPilot`, not waited for | WiZ has no separate "preview, don't save" field like Tuya DP 28; `previewOnlyKeys` is empty |
| `Look.offAfterSeconds` | none | no local countdown: capability flag off (§7) |
| `Restore(state)` | one `setPilot` with `state` + the mode's fields | same rule as Tuya: values only when it ends up on, so it doesn't flash |

**Round-trip drift.** Hue → RGB → hue is lossy (8-bit channels, white mixing). Without care, the colour wheel's thumb
jumps a few degrees each time the lamp reports back. Fix: the dialect remembers the last HSV it encoded per lamp; when
a report's `r,g,b,c,w` equal what that HSV encoded to, it returns the remembered HSV. Only a colour set by someone
else (WiZ app, wall remote) goes through the inverse conversion.

**Colour channels.** Your downlight is listed as RGBW, the BARDI bulbs were RGBWW (RGB + cold + warm). Nothing in the
app depends on the channel count: the dialect reads `nowc` and fills `w` alone (1 white channel) or `c` and `w`
(2 channels). White tone is always sent as `temp`, and the lamp's firmware mixes its own white LEDs.

## 4. The device interface in `core`

### 4.1 The two interfaces

```kotlin
/** The transport to one device: a socket for Tuya, a UDP peer for WiZ. Fields are a flat map of the device's own keys. */
interface DeviceLink : AutoCloseable {
    /** True while the device answers. Tuya: TCP up + heartbeats. WiZ: last reply/push younger than ~15 s. */
    val connected: StateFlow<Boolean>
    /** Changes the device reports on its own (switch, other app, timer). */
    val pushes: Flow<Map<String, Any?>>
    suspend fun open()                                  // Tuya: connect + handshake. WiZ: getPilot + registration
    suspend fun status(): Map<String, Any?>             // full current state
    suspend fun send(fields: Map<String, Any?>)          // waits for the device to accept, throws if it doesn't
    suspend fun sendNoWait(fields: Map<String, Any?>)    // for live preview
}

/** How one kind of light encodes the app's commands into fields and reads its state back. */
interface LightDialect {
    val capabilities: LightCapabilities                 // colour, whiteTone, effects, offTimer, livePreview
    val previewOnlyKeys: Set<String>                     // Tuya: {"28"}. WiZ: empty
    fun read(fields: Map<String, Any?>): LightState?
    fun encode(command: LightCommand, current: LightState?): Map<String, Any?>
    fun preview(command: LightCommand, current: LightState?): Map<String, Any?>?
}

class DeviceDriver(val link: DeviceLink, val dialect: LightDialect)
```

Why this shape and not a richer `Light` object with `setColour()` etc.:

- **It matches what `DeviceSession` already does.** Optimistic "expected" fields, push merging by key, preview
  conflation and reconnect-with-backoff are all key-based and transport-agnostic. Keeping the boundary at
  "flat map of fields" means none of that logic is rewritten, only re-typed.
- **The dialect is pure.** `encode`/`read` are functions of data, so the whole WiZ mapping (§3) is unit-tested with no
  network, the way `LightProfileTest` tests the Tuya one today.
- **Capabilities are explicit.** The UI can grey out what a lamp can't do (off-timer on WiZ) from
  `LightItem.capabilities` instead of `if (brand == …)` checks spread through screens.
- **The power strip fits too.** A socket is a `DeviceLink` plus a "switch dialect"; groups-and-scenes §2 already
  plans channels, and this interface is the first half of that.

### 4.2 How the Tuya code moves behind it (stage 1, behaviour unchanged)

1. `LightProfile` → `TuyaDialect : LightDialect` (keep a `typealias LightProfile = TuyaDialect` for one release so
   tests compile). `dpsFor` → `encode`, `previewFor` → `preview`, `live` → `previewOnlyKeys`.
2. New `core/.../tuya/TuyaLink : DeviceLink`, a thin adapter over `TuyaDevice`: `connected` maps
   `state == CONNECTED`, `pushes` maps `updates` through the existing `toPlainMap()`.
3. `DeviceEndpoint` → `sealed interface DeviceEndpoint { val id; val host }` with `Tuya(id, host, port, localKey)` and
   `Wiz(id = mac, host, signingKey: String?)`.
4. `HomeRuntime(scope, drivers: (DeviceEndpoint) -> DeviceDriver = DefaultDrivers)`. `DeviceSession` takes the driver,
   replaces `TuyaDevice` with `DeviceLink`, `profile` with `dialect`.
5. Tests: `HomeControllerTest`, `ScenesTest`, `AppFlowTest` only change the factory lambda. If they pass unchanged
   otherwise, the refactor provably didn't change Tuya behaviour.

### 4.3 The `wiz-lan` module

Plain Kotlin/JVM like `tuya-lan` (coroutines + serialization only, no Android), so the future hub reuses it.

```
wiz-lan/
  WizClient        one UDP socket for all WiZ lamps; request/reply by (ip, method); retries; signing
  WizPushListener  binds UDP 38900, routes syncPilot/firstBeat by mac; re-registers every 20 s
  WizDiscovery     broadcast registration, collect (ip, mac) for N seconds
  WizSigner        sigTs + HMAC-SHA256 over the exact params bytes
  testFixtures/FakeWizLamp   UDP fake on localhost (any port), optional "signed firmware" mode
```

Timings for an app (pywizlight's 13 s is for background polling):

| Call | Resend at | Give up | Why |
|---|---|---|---|
| `setPilot` from a tap or slider release | 0, 0.25, 0.6, 1.2 s | 2 s | the UI should say "didn't respond" quickly, like Tuya's 3 s |
| `getPilot` on open | 0, 0.5, 1.5 s | 3 s | matches the Tuya connect timeout |
| live preview | once, no retry | — | the next frame 160 ms later replaces a lost one; the release sends a real command |

`connected` for WiZ: true after a reply; false after a failed `send`/`status`, or when no `syncPilot` and no reply has
arrived for 15 s (pushes come every ~5 s while registered). That is how a downlight switched off at the wall shows as
offline, the same job heartbeats do for Tuya.

`DeviceSession`'s existing loop then works as-is: `open()` → `status()` → wait until `connected` is false → back off
and retry. Between retries the WiZ link also listens for a `firstBeat` with its MAC, and runs a discovery if it has
failed twice, to pick up a new IP (§7, DHCP).

## 5. Adding WiZ lamps to the app

Tuya lamps come in through the devices file because their `local_key` lives in the cloud. WiZ lamps need no cloud
key, so the app can find them itself:

1. **Pair each downlight in the WiZ app first** (WiZ app does the Wi-Fi setup; bardisucks doesn't).
2. In bardisucks: *Add lamps → Find WiZ lamps* runs discovery for 5 s, then for each MAC reads `getSystemConfig` +
   `getModelConfig`, and lists them as "WiZ colour downlight · 192.168.x.y". Unknown lamps are not added until picked
   (your sister's or a neighbour's WiZ lamps on the same Wi-Fi can show up too).
3. *Add by IP* as a fallback when the router blocks broadcasts.
4. If a lamp answers `"env":"pro"` and rejects a test write, the app asks once for the **WiZ home export** file and
   reads `udp_signing_key` from it, sealed with `KeyVault` like Tuya keys. One key per WiZ home covers all its lamps.

`DeviceConfig` gains `platform` (`"tuya"` default, so every existing `home.json` loads unchanged), `mac`, and a
`model` blob (module name, `cctRange`, `nowc`, `minDimLevel`) cached so the dialect works before the first reply.

## 6. Build order

Each stage ends green in CI and leaves the app shippable.

| # | Stage | What it proves | Size |
|---|---|---|---|
| 0 | **Probe the real downlight** from the laptop: `pip install pywizlight`, `wizlight discover`, then `getSystemConfig`, `getModelConfig`, `getPilot`, one `setPilot`. Record in `docs/devices/wiz-downlight-6in-14w.md` (like the BARDI device file) | module name, firmware, `cctRange`, `nowc`, `minDimLevel`; **whether writes need signing** with your WiZ app setting; push rate | an evening |
| 1 | **Seam refactor**, Tuya only (§4.2) | Tuya behaviour unchanged: every existing test passes with only the factory changed | small, mechanical |
| 2 | **`wiz-lan`**: `WizClient`, retries, `FakeWizLamp`; CLI `bardi wiz discover/status/set` | the transport works against the fake, then against the real downlight from the laptop | medium |
| 3 | **`WizDialect`** + unit tests for every row of §3 | the mapping, including round-trip drift and `minDimLevel` clamp, with no network | medium |
| 4 | **`WizLink`** + `HomeRuntime` wiring; a `HomeControllerTest` variant with one fake Tuya lamp + one fake WiZ lamp in one group | **mixed groups and scenes work** end to end; optimistic state and pushes behave like Tuya | medium |
| 5 | **Pushes + liveness**: `WizPushListener`, registration, 15 s offline rule, `firstBeat` IP healing | wall-switch off shows offline; changes from the WiZ app show up live | small |
| 6 | **Signing** (`WizSigner`, export import, `-32602/-32605` handling) | writes work on signed firmware. Moves up to stage 2 if stage 0 shows the downlight needs it | small |
| 7 | **App**: "Find WiZ lamps" screen, capability-aware controls (hide off-timer for WiZ), device details showing model + firmware | usable on the phone and the Huawei tablet | medium |

Stage 0 comes first because three design choices hang on it: signing now or later, `w` vs `c`+`w`, and the
`dimming` floor. Each costs nothing to check and real rework to get wrong.

## 7. Risks

| Risk | Effect | Handling |
|---|---|---|
| **Local communication off**, or "Only verified controls" without the key | every command ignored or rejected | stage 0 checks the setting; the app maps no-reply-at-all on a just-discovered lamp to a hint "Turn on local communication in the WiZ app (Settings → Security)", and `-32605` to "signing key needed" |
| **Signed firmware** (1.39+) | unsigned writes fail with `-32602` | stage 6, or earlier if stage 0 shows it. Reads still work, so the app can show state even before the key is added |
| **Phone clock wrong** | signed writes rejected (`sigTs` older than ~1 min) | error text says to check the time; nothing else to do |
| **IP changes (DHCP)** | lamp goes "unreachable" | MAC is the id; heal via `firstBeat` and re-discovery. Still recommend a **DHCP reservation** in the router for both downlights: it removes the problem rather than recovering from it |
| **Wall switch off** | lamp silent, UDP gives no error | 15 s no-push rule → offline. Keep the wall switch on and use the app (as planned for the renovation) |
| **No local off-timer** | scene "turn off after" can't run on the lamp | v1: the capability flag hides the off-timer for WiZ lamps in the scene editor, with a line saying why. An app-side timer would die when Android freezes the app, so it would be a false promise. The mini-PC hub (architecture §2.3) can run real timers later |
| **Colour mapping** (RGBW vs RGBWW, pastels, drift) | colours look off or the wheel thumb jumps | §3 rules + remembered-HSV; tune pastel mixing against the real lamp in stage 3 |
| **Port 38900 busy** (another app on the phone listening for WiZ pushes) | no pushes | fall back to polling `getPilot` every 3 s while the app is on screen (pywizlight does the same) |
| **Broadcast blocked** by the router or AP isolation | discovery finds nothing | *Add by IP*; also the reason pushes might not arrive, which the polling fallback covers |
| **UDP datagram loss** | a command silently lost | resend schedule in §4.3, and the session's existing "didn't respond" event |
| **WiZ app still used in parallel** | state changes from two places | fine: `syncPilot` pushes keep bardisucks current; WiZ has no single-connection limit like some Tuya devices |

## 8. Tests

- **`wiz-lan`**: `FakeWizLamp` (UDP on a random localhost port, configurable reply delay, packet drop rate, signed
  mode). Tests for: reply matched by method, late reply to a retry ignored, give-up timing, error codes, registration
  and `syncPilot` routing by MAC, discovery collecting several fakes. A known-answer test for signing using
  pywizlight's vector (key `00112233…eeff`, `{"state":true}`, `sigTs 1790441723` →
  `vARMv4JpVsxYabcBovABd25ISBzYT8+71v0CUtpU1sg=`), so our HMAC matches the reference byte for byte.
- **`WizDialect`**: table tests per §3 row; round trip HSV → fields → HSV equals the input; `minDimLevel` clamp;
  `cctRange` scaling at both ends; `Restore` of an off state sends only `state:false`; `Look` with `offAfterSeconds`
  is dropped and reported as unsupported.
- **Refactor safety**: the existing `HomeControllerTest`, `ScenesTest`, `LightProfileTest`, `AppFlowTest` pass with
  only the factory changed (stage 1 gate).
- **Mixed home**: one fake Tuya lamp + one fake WiZ lamp in the built-in "all lamps" group: power, colour,
  keep-ratio brightness, a toggle scene and its restore all reach both.
- **Liveness**: fake WiZ lamp stops answering and stops pushing → session shows unreachable within ~17 s; fake comes
  back on a new port/IP and sends `firstBeat` → session reconnects without user action.
- **Real lamp** (manual, from the laptop CLI, then the phone): the stage 0 checklist again on the final build, plus
  colour accuracy by eye against the WiZ app for red, warm white, and a pastel.

## 9. Open questions for Shika

1. **WiZ app security setting:** "Allow all controls" (simplest, any device on your Wi-Fi can control the lamps) or
   "Only verified controls" (needs the signing key in bardisucks, safer on a shared Wi-Fi). Signing gets built either
   way if the firmware demands it; this choice only decides whether it's needed on day one.
2. **Off-timer on WiZ lamps:** hide it for now (recommended) or keep showing it with a "runs only while the app is
   open" warning.
