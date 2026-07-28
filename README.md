# jraxion_lib

Compatibility layer for JRaxion FiveM resources. Point a script at this library and it works on QBCore, ESX or Qbox, with whichever inventory and notification resources the server already runs.

![Platform](https://img.shields.io/badge/platform-FiveM-orange)
![Frameworks](https://img.shields.io/badge/frameworks-QBCore%20%7C%20ESX%20%7C%20Qbox-blue)
![Language](https://img.shields.io/badge/language-Lua-000080)
![Licence](https://img.shields.io/badge/licence-MIT-green)

## Installation

Every push to `main` publishes a [GitHub Release](https://github.com/JRaxion-Development/jraxion_lib/releases) with a zip that extracts to a folder named **`jraxion_lib`** — ready to drag straight into `resources/`, with no `jraxion_lib-main` suffix to rename.

1. Download `jraxion_lib-vX.Y.Z.zip` from the latest release.
2. Extract it and move the `jraxion_lib` folder into `resources/`.
3. Add `ensure jraxion_lib` to your `server.cfg`.

Make sure it starts **before** any JRaxion resource that depends on it.

## Auto-detection

Leave a compatibility option in `shared/config.lua` set to `nil` and the library picks the matching adapter automatically, based on which supported resources are already running on your server.

The chosen adapter is cached in `Config.AutoDetected`, which is worth inspecting with `Config.Debug` enabled if a resource is binding to the wrong framework or inventory.

Set an option explicitly to override auto-detection.

## Configuration

`shared/config.lua` holds the framework, inventory and notification settings, plus the supported-resource list used for detection.

## Documentation

See [`docs.md`](docs.md) in this repository for the API.

## Versioning

Bump `version` in `fxmanifest.lua` to control the release name generated on the next push to `main`.

## Credits

Forked from **peuren_lib** by Peuren Development. Their [original documentation](https://peuren-development.gitbook.io/peuren/peuren_lib/installation) still covers most of the shared API surface.

## Our resources

More JRaxion scripts at **[jraxion.tebex.io](https://jraxion.tebex.io/)**.

## Licence

MIT — see [`LICENSE`](LICENSE).
