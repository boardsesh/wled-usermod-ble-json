# WLED BLE JSON usermod

WLED runtime lighting control over direct BLE GATT. Independent external usermod;
no WLED core edits. Protocol: [protocol.md](protocol.md).

**Opt-in beta firmware. Hardware, factory OTA and real-phone qualification is not complete.**
[Beta 0.1.0-beta.2](https://github.com/boardsesh/wled-usermod-ble-json/releases/tag/0.1.0-beta.2)
can be installed by the wall owner through Boardsesh after explicitly accepting
beta testing and confirming the controller model. Beta.2 accepts a Gledopto
GL-C-015WL-D with classic ESP32, 4 MB flash, running either stock WLED 16.0.1
(`/json/info` brand `WLED`, product `FOSS`) or measured factory WLED 0.15.4
(brand and product `GLEDOPTO`). Other factory/custom builds remain unsupported
until a matching source profile is added. A successful compilation
does not establish OTA safety. Export the configuration/preset backup before
installing; interrupted installation or changed settings may require recovery.

The manifest identifies these releases as `channel: "beta", qualified: false`.
Neither the beta label nor owner consent claims hardware qualification. Audio is
preferred; the separately labeled no-audio fallback needs additional owner consent.
Boardsesh clients that only accept qualified releases keep installation disabled.

## Source profiles

A release is offered only to controllers whose `/json/info` matches one of its
`sourceProfiles`. Measured profiles live in [`profiles/`](profiles/), ready to copy
into a release entry:

- [`gledopto-factory-0.15.4.json`](profiles/gledopto-factory-0.15.4.json): the
  firmware a GL-C-015WL-D ships with (`ver` `0.15.4`, brand and product
  `GLEDOPTO`). Its `settingsChanges` list the keys WLED 16.0.1 and these builds
  drop or change, so the app's settings check expects them. Measured on a real
  unit: factory flash restored, then an `/update` upload over `WLED-AP`. The audio
  and no-audio builds left an identical `cfg.json` and `presets.json`, so one list
  covers both.

Add it only to releases built with `-D WLED_USE_SHARED_RMT` (from `c749044` on).
`0.1.0-beta.1` boot-loops on this controller, and adding the profile there would
offer it to every factory GL-C-015WL-D.

## Use in another WLED build

Pinned baseline: WLED 16.0.1, commit `29b389df1c1aaec6ff53aea742d17063b985906c`.
Pinned radio library: NimBLE-Arduino 2.5.2. PlatformIO 6.1.18.
Use WLED's standalone mechanism:

```ini
[env:my_ble_controller]
extends = env:esp32dev
build_flags = ${env:esp32dev.build_flags} -fno-common -D WLED_USE_SHARED_RMT
custom_usermods =
  ${env:esp32dev.custom_usermods}
  https://github.com/boardsesh/wled-usermod-ble-json.git#<reviewed-commit>
```

`-fno-common` prevents tentative NimBLE globals from resolving against the
pinned Tasmota core's older bundled privacy object. Full-feature generic builds
may need the optional-integration trims in the supplied profiles to fit 4 MB OTA.

**`-D WLED_USE_SHARED_RMT` is required on classic ESP32.** Without it WLED drives
LEDs with `NeoEsp32RmtHI`, which, when the core has `CONFIG_BTDM_CTRL_HLI`, joins
the Bluetooth controller's level-4 interrupt from WLED's core 1 while the
controller uses it on core 0. IDF 4.4 keeps one level-4 save area for both cores,
so overlapping interrupts corrupt each other: the controller boot-loops with a
core 0 `IllegalInstruction` and a core 1 `Double exception` once LEDs and Wi-Fi
start. The shared RMT driver uses an ordinary interrupt. Check a real strip for
flicker under Wi-Fi load.

While enabled, the module keeps Wi-Fi modem sleep on: classic ESP32 aborts in
`esp_wifi_set_ps(WIFI_PS_NONE)` when Bluetooth runs, and WLED applies that setting
from "Disable WiFi sleep" when a network is configured (Gledopto factory settings
have it ticked). WLED saves the corrected setting with its next configuration
write. Ticking the option again in Wi-Fi settings while Bluetooth runs can still
abort before the module corrects it, because WLED reconnects before usermods run;
closing that needs WLED to skip `WiFi.setSleep(false)` while Bluetooth is up.

Generic builds default to disabled: enable **BLE JSON / enabled** in WLED Usermod
Settings. Boardsesh build profiles default enabled on first install only. A saved
false setting is respected on subsequent updates. No GPIO, LED, relay, microphone,
network, preset, or power-limit configuration is hardcoded or persisted by this mod,
except Wi-Fi modem sleep (above). The controller advertises WLED's device name and
serial (`Norte izquierda#C0559C`); see [protocol.md](protocol.md#advertising).
No pairing or bonding is required. Any nearby client can control runtime lighting
while enabled. The service deliberately cannot configure Wi-Fi, reboot, save
presets or install firmware.

## Build and verify candidates

```sh
python -m pip install platformio==6.1.18
git clone https://github.com/wled/WLED.git ../WLED
git -C ../WLED checkout 29b389df1c1aaec6ff53aea742d17063b985906c
python tools/build.py --wled ../WLED --environment boardsesh_ble_audio
python tools/build.py --wled ../WLED --environment boardsesh_ble_no_audio
c++ -std=c++17 -Wall -Wextra -Werror -I../WLED/wled00/src/dependencies/json -Isrc tests/host.cpp -o /tmp/ble-json-host
/tmp/ble-json-host test-vectors.json
```

The pinned build configuration retains the standard 4 MB partition table with two
`0x180000` (1.5 MiB) application slots. The build tool refuses modified partitions
and oversized images, and produces a candidate `.bin`, SHA-256 and size report.
It never flashes hardware. Both profiles preserve LED drivers, the JSON API,
web settings, Wi-Fi and OTA; unrelated integrations are trimmed before audio.
The audio-disabled profile is separately identified and must never be silently
substituted for the audio build. The no-audio module retains the dormant
`AudioReactive` configuration through WLED saves, including microphone settings,
so a later audio-enabled update can restore that configuration. WLED source/build inputs are pinned; upstream
build timestamps and dependency resolution are not yet proven bit reproducible.

BLE callbacks only buffer bounded frames and connection events. Validation and
WLED state application happen on the main loop, under the JSON lock. Indications
are sent one fragment at a time, waiting for acknowledgement. Disconnect, fragment
timeout and OTA suspension discard pending work. Invalid framing closes the
connection because no request ID can safely be recovered. Well-framed invalid
requests return explicit errors. Acknowledgement confirms WLED applied the
request; it cannot confirm physical LED output.

## Qualification before a beta becomes stable

First target: Gledopto GL-C-015WL-D, classic ESP32, 4 MB. Record exact source
firmware identity, partition table and OTA slot size on real hardware. Test an
in-place `/update` upload from the factory firmware and stock WLED 16.0.1, without
repartitioning or replacing filesystem contents. Verify preserved LED count,
chipset, color order, GPIOs, relay, microphones, Wi-Fi, presets and saved BLE setting.
Test locked OTA/PIN, interrupted upload, reboot identification, subsequent update,
and stock-WLED return. Repeat for the separately named no-audio build if offered.

Run real Android/iOS 500/1000-pixel lighting, configured bounds, clear/replace,
brightness/nightlight rearming, audio/climbing switching, two-phone handoff,
background, sign-out and another board connection. Obtain independent Astra BLE
review. Record evidence and artifact hash before marking any release qualified or
stable. The beta manifest uses only the verified CI-built assets with matching
size/SHA-256 reports; it does not change the image, partition table, or controller
settings. Betas require explicit owner consent in addition to source-profile,
architecture, flash-size, model, backup, checksum and OTA-lock checks. The owner
confirms and initiates every installation; publishing a beta never flashes a device.
