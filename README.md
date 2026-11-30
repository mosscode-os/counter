# Zähler

Die erste Store-App für Mosscode: zählt mit zwei Tasten (+1, −1), setzt auf Null zurück, merkt sich den Stand im eigenen Key/Value-Speicher und meldet jeden Zehner als Mitteilung. Der kleinste Einstieg in eine WebAssembly-App.

| | |
| --- | --- |
| ID | `org.mosscode.counter` |
| Version | 1.1.0 (aus `app.json`; Tags `vX.Y.Z`) |
| Gate-ABI | ab 0.14 |
| Rechte | `NOTIFY` |

Zeigt: Widgets, Ereignisse, `mc_kv_get/set`, `mc_notify` (Recht `NOTIFY`).

Sprachen: Deutsch und Englisch (Texte in `assets/strings.txt`, Name und Beschreibung in `app.json` unter `i18n`); die App folgt der Systemsprache.

## Bauen

Braucht das [Mosscode-SDK](https://github.com/mosscode-os/sdk) (clang mit dem Ziel `wasm32`, `wasm-ld`) und das Werkzeug `spore` aus dem OS-Repo. Liegen `sdk/` und `mosscode/` neben diesem Repo oder eine Ebene höher (Arbeitsordner mit `apps/<app>`), genügt:

```sh
./build.sh            # -> build/org.mosscode.counter-1.1.0.spore
```

Sonst das SDK mit `MOSSCODE_SDK=/pfad/zum/sdk` angeben. In den Store kommt die App über den Katalog [mosscode-os/spores](https://github.com/mosscode-os/spores) (`apps/org.mosscode.counter/spore.json`), der sie aus einem festen Commit dieses Repos baut und signiert.

Zum Ausprobieren im Simulator: App entpackt nach `sd/apps/org.mosscode.counter/` legen (`app.json`, `app.wasm`) und in den Einstellungen den Entwicklermodus einschalten, siehe SDK-README.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
