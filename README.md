# Deckloud

Deckloud opens your Nextcloud Deck boards on Mac, Windows, Linux, iPhone, iPad, and Android. This repository has downloads, issues, and translations. There is no source code here. The app is not open source.

| | |
| --- | --- |
| iPhone and iPad | [App Store](https://apps.apple.com/app/id6756962555?pt=128286558&ct=github-readme&mt=8) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.hweihwang.deck&referrer=utm_source%3Dgithub.com%26utm_campaign%3Dgithub-readme) |
| Mac (Apple Silicon) | [stable-macos-arm64-Deckloud.dmg](https://github.com/hweihwang/nextcloud-deck-desktop-releases/releases/latest/download/stable-macos-arm64-Deckloud.dmg) |
| Windows x64 | [win-x64-Deckloud-Setup.zip](https://github.com/hweihwang/nextcloud-deck-desktop-releases/releases/latest/download/win-x64-Deckloud-Setup.zip) |
| Linux x64 | [linux-x64-Deckloud-Setup.tar.gz](https://github.com/hweihwang/nextcloud-deck-desktop-releases/releases/latest/download/linux-x64-Deckloud-Setup.tar.gz) |
| Linux ARM64 | [linux-arm64-Deckloud-Setup.tar.gz](https://github.com/hweihwang/nextcloud-deck-desktop-releases/releases/latest/download/linux-arm64-Deckloud-Setup.tar.gz) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.png">
  <img src=".github/assets/hero-light.png" width="960" alt="Deckloud on a Mac, an iPad, and an iPhone, showing a Nextcloud Deck board, a Gantt timeline, and the Today list">
</picture>

Opened boards work offline for reading and editing. Changes sync later. Today lists due cards from all boards.

## Requirements

- Apple Silicon Mac, macOS 14+
- Windows 11 x64
- Linux x64 or ARM64, tested on Ubuntu 24.04 (GTK 3, WebKitGTK 4.1, unlocked keyring like GNOME Keyring)
- Nextcloud Deck 1.6+ to edit

## Install

Mac: drag Deckloud from the disk image to Applications (signed and notarized by Apple), or:

```sh
brew install --cask hweihwang/nextcloud-deck/deck-desktop
```

Windows: open the zip and run `Deckloud-Setup.exe`. It is not signed. At "Windows protected your PC", click "More info", then "Run anyway". Or:

```sh
winget install Deckloud.Deckloud
```

Linux (Flatpak):

```sh
flatpak install https://deckloud.com/flatpak/com.deckloud.Deckloud.flatpakref
```

Linux without Flatpak: check architecture, unpack, and run the installer inside without sudo:

```sh
uname -m # x86_64 = x64, aarch64 = ARM64
tar -xzf linux-x64-Deckloud-Setup.tar.gz
```

Every release includes `SHA256SUMS.txt`.

## Update and remove

Deckloud updates itself. You can turn that off in Settings. Homebrew, winget, and Flatpak update their own copies.

Remove: drag to Trash on Mac, use Apps in Settings on Windows, or run:

```sh
# Mac (Homebrew)
brew uninstall --cask deck-desktop

# Linux (archive)
~/.local/share/com.hweihwang.nextcloud-deck/stable/uninstall

# Linux (Flatpak)
flatpak uninstall com.deckloud.Deckloud
```

Local data: `~/Library/Application Support/Deckloud` (Mac), `%APPDATA%\Deckloud` (Windows), `~/.config/deckloud` (Linux). Boards stay on Nextcloud.

## Pricing

Free for one account, no time limit. Pro (once, VAT included: one app €39; all three apps, up to 4 people at home on computers, €59 through 19 March 2027, €79 after) adds reminders before due dates, repeating cards, Team view, more accounts, and no monthly limits on 5 Android devices and every computer with your Nextcloud. If you bought on a phone, link one computer once with the code the desktop app shows, and every computer with your Nextcloud has Pro. Organizations (5+ people): €18/person/year + VAT; new orders €24 from 1 April 2027; buy earlier to keep €18 as long as you renew. See [deckloud.com/pricing](https://deckloud.com/pricing/).

## Data

Browser sign-in supports two-factor and creates a password you can revoke in Nextcloud. Boards go directly between your computer and Nextcloud.

Deckloud also checks GitHub for updates, asks us about an organization license with a hashed server address, and sends usage and error reports without names or content (you can turn those off in Settings). See [deckloud.com/privacy](https://deckloud.com/privacy/).

## Support

Bugs or requests: open a public issue here or email support@deckloud.com. Security: use "Report a vulnerability" under Security (private).

Translations are in `translations/`. Pull requests with corrections are welcome.

Deckloud is independent, not affiliated with Nextcloud GmbH.
