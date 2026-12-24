# HaShem — Interactive Hebrew Names of God

A single-page web app that displays sacred Hebrew names of God (HaShem) in giant animated typography. Pick a name from a searchable list, randomize it, scatter its letters, rotate it vertically, or flip the theme — all in a full-screen presentation suitable for meditation, prayer, and study.

![HaShem screenshot](screenshot.png)

**Live version:** <https://radius.center/hashem/hashem.html>

Current version: **1.7.0** — see [Version history](#version-history) and the [version badge on the help page](https://radius.center/hashem/help.html).

## Features

- **118 Hebrew divine names and phrases** — choose from a searchable dropdown (powered by the Chosen jQuery plugin)
- **Giant animated display** — the selected name fills the screen with a flickering flame animation that you can toggle on and off
- **Randomizer** — show a random name with a shuffle animation
- **Adjustable text size** — use the `+` / `−` buttons, hold and drag on the name, or scroll the mouse wheel
- **Orientation toggle** — display the name horizontally or vertically (right-to-left writing mode)
- **Dice scatter** — explode the letters apart and reassemble them; while scattered, drag any letter, scroll over it to resize, or hold Shift/Ctrl/Cmd while scrolling to rotate it
- **Touch gestures** — on a touch screen, pinch to zoom and twist to rotate a scattered letter; pinch or twist the background to scale and spin all the letters together
- **Day / night theme** — invert the colors with the sun/moon button
- **Remembers your choices** — the selected name and theme are saved in `localStorage`
- **Mobile friendly** — enlarged tap targets and a grid-based control bar on small screens, and the displayed name automatically shrinks to fit the viewport when it would otherwise overflow
- **Help page** — `help.html` explains every control and the background of the names, with the current version at the top
- **Android app** — `hashem.apk` packages the live site as a Trusted Web Activity (see [Android app](#android-app))
- **Self-host installer** — `INSTALL.sh` (macOS/Linux) and `INSTALL.ps1` (Windows) fetch the latest version from GitHub into a local web server
- **Zero build step** — plain static HTML, CSS, and JavaScript

## Controls

The toolbar across the top contains (left to right):

| Icon | Action |
| --- | --- |
| ▲ | Show / hide the control bar |
| Flame | Toggle the fire animation |
| Circular arrows | Display a random name |
| Vertical arrows | Switch between horizontal and vertical text |
| Die | Scatter the letters and reassemble them |
| − / + | Decrease / increase the display size |
| Sun / moon | Invert the color theme |

You can also type a name directly into the search field of the dropdown.

## Running locally

No installation or build is required. Either:

1. Open `hashem.html` (or `index.html`, which redirects to it) directly in a browser, or
2. Serve the folder with any static file server and browse to it:

   ```bash
   python -m http.server 8000
   # then visit http://localhost:8000/hashem.html
   ```

## Install it on your own web server

HaShem is static HTML and JavaScript: it needs **no Node.js, PHP, or database** — only **Git** (to fetch the app from GitHub) and a **web server** (Apache, Nginx, or IIS on Windows).

Two installers are included because Windows and Unix systems do not share a built-in scripting runtime — there is no single script that runs out of the box on all three:

| OS | Script | Run it with |
| --- | --- | --- |
| Windows | `INSTALL.ps1` | PowerShell (as Administrator, so IIS and `C:\inetpub` can be written): `powershell -ExecutionPolicy Bypass -File .\INSTALL.ps1` |
| macOS | `INSTALL.sh` | Terminal: `./INSTALL.sh` (or `bash INSTALL.sh`) |
| Linux | `INSTALL.sh` | Terminal: `./INSTALL.sh` (or `sudo bash INSTALL.sh`) |

Each script:

1. Detects the operating system and package manager (apt, dnf, yum, pacman, zypper, Homebrew, winget/Chocolatey, IIS on Windows).
2. Checks the pre-requirements — Git and a web server (Apache or Nginx on macOS/Linux, IIS on Windows).
3. If something is missing, explains that it is needed and asks before installing the latest stable version. If it is already installed, checks whether a newer stable version is available and asks whether you would like to upgrade — the upgrade is optional.
4. Clones the latest version of the app from `https://github.com/bumpper/HaShem.git` and copies it into the web server's document root in a folder named `hashem`, e.g. `/var/www/html/hashem`, `/Library/WebServer/Documents/hashem`, or `C:\inetpub\wwwroot\hashem`.
5. Prints the installed version, folder, URL (`http://localhost/hashem/`), help page and Android APK link when finished.

Options: `--yes` / `-Yes` accept the prompts non-interactively, `--dry-run` / `-DryRun` show what would happen without changing anything, and `--webroot DIR` / `-WebRoot DIR` override the detected document root. `INSTALL.sh` also accepts `--server apache|nginx`.

## Android app

`hashem.apk` is the HaShem web app wrapped as an Android Trusted Web Activity, pointing at `https://radius.center/hashem/`. It opens full-screen without browser controls and always shows the live site, so web updates appear in the installed app automatically. The APK's `versionName` mirrors the web app's version (`VERSION`) and its `versionCode` is `major*10000 + minor*100 + patch`.

- Download or sideload: `https://radius.center/hashem/hashem.apk` — copy it to the phone and tap it, or `adb install hashem.apk`.
- Package: `center.radius.hashem`; the signing certificate SHA-256 is verified through `https://radius.center/.well-known/assetlinks.json`.
- Rebuilt on every release: bump `VERSION`, update the version badge and README, then run the Android build (`hashem-android/build-apk.sh` on the maintainer's PC), which regenerates the APK as `hashem.apk` and copies it into this folder.
- iOS: `hashem.ipa` is only packaged on a macOS machine with Xcode (`hashem-ios/build-ipa.sh`); it is skipped on Windows until the update is run from a Mac.
- The `hashem-android/` and `hashem-ios/` source folders (build scripts, signing key, Xcode project) live inside this folder but are listed in `.gitignore`, so they are not committed or installed by the installers.

## Version history

Versioning is semantic (`MAJOR.MINOR.PATCH`): new features bump the minor version, fixes and housekeeping bump the patch version. `VERSION` is the source of truth. On every update, the same number must be updated in all of these places:

1. `VERSION`
2. The **Current version** line at the top of this README (`Current version: **X.Y.Z**`) and a new row in the [Version history](#version-history) table
3. The version badge at the top of `help.html` and the `app-version` meta tags in `hashem.html` and `help.html`
4. The Android `versionName` (via `hashem-android/build-apk.sh`, which reads `VERSION`)

The app was unversioned until 1.7.0. Earlier versions below are reconstructed from the repository history:

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | 2025-10-03 | Initial release: 118 Hebrew names in a searchable dropdown, flame animation, randomizer, size and orientation controls, day/night theme |
| 1.0.1 | 2025-10-14 | Updated icon set (new `favicon.png`) |
| 1.1.0 | 2026-07-13 | Custom text ability; fire icon assets added |
| 1.2.0 | 2026-07-14 | Expanded top toolbar with the randomizer, flame toggle and arrow icons |
| 1.3.0 | 2026-07-17 | Scatter (dice) mode and vertical orientation |
| 1.4.0 | 2026-07-18 | Drag scattered letters; light/dark mode; smooth scrolling; per-letter font size and rotation after scatter |
| 1.4.1 | 2026-07-18 | Transparent icon backgrounds; extra spacing between icons and screen edge |
| 1.5.0 | 2026-12-06 | Mobile layout: enlarged top controls; displayed name auto-shrinks to fit small screens |
| 1.5.1 | 2026-12-07 | SEO metadata; README with screenshot |
| 1.6.0 | 2026-12-13 | Touch gestures on scattered letters: pinch to zoom and twist to rotate |
| 1.7.0 | 2026-12-23 | Version tracking (`VERSION`); help page with version badge; installers (`INSTALL.sh`, `INSTALL.ps1`); Android APK, web manifest and icons |

## Files

| File | Purpose |
| --- | --- |
| `hashem.html` | The application (all logic and styling hooks) |
| `index.html` | Entry point that redirects to `hashem.html` |
| `help.html` | Help, the toolbar reference, background on the names, and the version badge at the top |
| `VERSION` | Current app version (semantic `MAJOR.MINOR.PATCH`), read by the release process and Android build |
| `manifest.json`, `icons/` | Web app manifest and Android/PWA icons (192, 512, maskable 512) |
| `hashem.apk` | Android Trusted Web Activity package of the live app |
| `INSTALL.sh` | Installer for macOS and Linux |
| `INSTALL.ps1` | Installer for Windows |
| `DEMO.html` | Full-viewport iframe wrapper for embedding the live site |
| `chosen*.css` / `chosen*.js` | Chosen plugin (v1.4.2), customized for this app |
| `*.png` | Icon assets in black and white variants |

## Built with

- HTML5, CSS3, and vanilla JavaScript
- [jQuery 1.6.4](https://ajax.googleapis.com/ajax/libs/jquery/1.6.4/jquery.min.js) (loaded from Google CDN)
- [Chosen 1.4.2](https://github.com/harvesthq/chosen) by Harvest, bundled and customized
- System Hebrew fonts (FrankRuehl, Narkisim, David, Aharoni) with Verdana/serif fallbacks

## License

MIT — see [LICENSE](LICENSE).

## Author

Daniel Neiderhiser — <https://radius.center/hashem/>
