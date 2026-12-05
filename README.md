# Counter

**English** · [Deutsch](README.de.md)

> [!WARNING]
> **Never tested on real hardware.** Mosscode has so far only run in the desktop simulator and in host tests. The drivers for the M5Stack PaperMono (e-paper, touch, LoRa, NFC, power) have not run on a real device yet; hardware bring-up starts in mid-December 2026. Flashing may fail or leave the device in a state that needs recovery. Use at your own risk.

The first store app for Mosscode: counts with two buttons (+1, −1), resets to zero, remembers the value in its own key/value storage and posts a notification at every multiple of ten. The smallest way into a WebAssembly app.

|  |  |
| --- | --- |
| <img src="docs/images/11-zaehler-von-sd.png" width="200" alt="The counter on screen"> | <img src="docs/images/10-store-installiert.png" width="200" alt="Counter marked as installed in the store"> |
| The app | Installed in the store |

Screenshots from the simulator, German UI.

| | |
| --- | --- |
| ID | `org.mosscode.counter` |
| Version | 1.1.0 (from `app.json`; tags `vX.Y.Z`) |
| Gate ABI | from 0.14 |
| Permissions | `NOTIFY` |

Shows: widgets, events, `mc_kv_get/set`, `mc_notify` (permission `NOTIFY`).

Languages: German and English (texts in `assets/strings.txt`, name and description in `app.json` under `i18n`); the app follows the system language.

## Building

Needs the [Mosscode SDK](https://github.com/mosscode-os/sdk) (clang targeting `wasm32`, `wasm-ld`) and the `spore` tool from the OS repo. If `sdk/` and `mosscode/` sit next to this repo or one level up (a working folder with `apps/<app>`), this is enough:

```sh
./build.sh            # -> build/org.mosscode.counter-1.1.0.spore
```

Otherwise point to the SDK with `MOSSCODE_SDK=/path/to/sdk`. The app reaches the store through the catalog [mosscode-os/spores](https://github.com/mosscode-os/spores) (`apps/org.mosscode.counter/spore.json`), which builds it from a pinned commit of this repo and signs it.

To try it in the simulator: put the unpacked app into `sd/apps/org.mosscode.counter/` (`app.json`, `app.wasm`) and switch on developer mode in the settings, see the SDK README.

## License

MIT, see [LICENSE](LICENSE).
