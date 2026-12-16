# RustySalamander-Search

Search: a plugin for [RustySalamander](https://github.com/nocturneop15/RustySalamander). Finds files and folders by name (wildcards or regular expressions) and by the text inside files.

## Install

In RustySalamander 0.9.23-beta or later: Settings → Plugins, select **Search**, **Install**. The program's update check offers newer releases.

By hand: close RustySalamander and unzip `search-<version>-api<interface>.zip` from a release into the `plugins` folder next to `rustysalamander.exe` (it holds the folder `search`).

## Build

Windows, the GNU Rust toolchain and WinLibs MinGW-w64 (as RustySalamander; `rust-toolchain.toml` picks the target). The program's shared crates (`sal-plugin-api`, `sal-core`) come from the RustySalamander repository, at the release tag named in `Cargo.toml`.

```powershell
. .\env.ps1
cargo test
.\package.ps1        # target\release\dist: the plugin folder and its release zip
```

Releases are tagged `search-v<version>`, with the zip `search-<version>-api<interface>.zip` attached; the changes are in [CHANGELOG.md](CHANGELOG.md).

## License

GNU General Public License, version 2 or (at your option) any later version. See [LICENSE](LICENSE).
