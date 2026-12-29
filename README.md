# Navi

A native file manager for Windows 11 that looks and behaves like File Explorer, written in Rust.

Navi is a pixel-level clone of File Explorer built to be used every day. The window is drawn with
Win32, Direct2D, DirectWrite and DirectComposition, and the files come from the Windows shell
itself, so your Quick access pins, folder views, context menus, thumbnails and cloud folders are
the ones you already have.

![Navi showing a folder in Details view with three tabs](.github/screenshots/details.png)

| Large icons and details pane | Search |
| --- | --- |
| ![Image thumbnails with the details pane open](.github/screenshots/large-icons.png) | ![Search results with the matching text highlighted](.github/screenshots/search.png) |

Navi follows the system theme, dark or light:

![The Settings page in the light theme](.github/screenshots/settings-light.png)

## Features

**From File Explorer**

- Tabs that reorder, tear off into a new window and move between windows.
- All eight folder views, with sorting, grouping, column filters and the shell's full list of
  columns. View settings are shared with File Explorer in both directions.
- Breadcrumbs, address suggestions, typed paths, environment variables and `shell:` locations.
- Search with the Windows query syntax, search options and results that stream in as they are
  found.
- Details and preview panes, using the preview handlers installed on your PC.
- Context menus with your installed shell extensions, including "Show more options".
- Copy, move, rename, delete and undo through the shell, with drag and drop to and from other apps.
- Home, Gallery, This PC, Libraries, Network, Recycle Bin and ZIP folders.

**Added by Navi**

- Folder sizes in the Size column, calculated in the background. You choose whether to scan SSDs,
  hard drives and network drives.
- [zoxide](https://github.com/ajeetdsouza/zoxide) in the address bar: type a few words to jump to
  a folder you use often.
- A choice of new tab or new window for folders opened from other apps and for Win+E.
- An option to make Navi the default file manager. Turning it off restores File Explorer.

The interface is available in English and Brazilian Portuguese and follows the Windows display
language. Dates and numbers follow your regional format.

## Install

Navi needs Windows 11 on a 64-bit x86 PC.

1. Download `Navi-Setup-<version>.exe` from the
   [latest release](https://github.com/Frenvius/Navi.exe/releases/latest).
2. Run it. It installs for your user only and does not ask for administrator permission.

The installer is not code signed, so Windows SmartScreen may show a warning. Each release includes
a `SHA256SUMS.txt` file to check the download against.

Installed copies check GitHub for new releases. When there is one, a button appears next to the
Settings gear, and the update installs only when you click it.

### Experimental: folders opened through explorer.exe

Settings has an experimental option that also redirects folders launched directly through
`explorer.exe`. It is off by default and needs administrator permission. Microsoft Defender has
flagged this integration and may quarantine it. Read the warning in the app before you turn it on.

## Command line

```text
navi [--new-window | --reuse-window | --new-tab] [--] <folder>
navi [/select,<item> | --select <item>]
```

`<folder>` can be a path, a path with environment variables or a shell location such as
`shell:Downloads`.

## Build from source

You need the stable Rust toolchain for `x86_64-pc-windows-msvc` and the Windows SDK, which provides
the resource compiler.

```sh
git clone https://github.com/Frenvius/Navi.exe.git
cd Navi.exe
cargo build --release
```

The app is written to `target/release/navi.exe`. To run the tests:

```sh
cargo test --bin navi
```

| Path | Contents |
| --- | --- |
| `src/ui` | Windows, rendering, input, lists, menus and panes |
| `src/app` | Rules that do not depend on the UI: tabs, selection, sorting, sessions |
| `src/shell` | Windows shell integration: listing, icons, menus, file operations, search |
| `src/explorer_host` | The experimental `explorer.exe` integration |
| `translations` | English and Brazilian Portuguese text |
| `installer` | Inno Setup script |

## Report a problem

Open an [issue](https://github.com/Frenvius/Navi.exe/issues) with your Windows version and the
steps to reproduce it. If Navi crashed, there is a report in `%LOCALAPPDATA%\Navi\crashes`. Reports
stay on your PC and can contain file paths, so look through one before you attach it.

## License

[GPL-3.0-or-later](LICENSE).

Navi is an independent project and is not affiliated with or endorsed by Microsoft. Windows and
File Explorer are trademarks of Microsoft.
