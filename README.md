[![The fast file manager for Mac. A paper bird with files for a tail holds one in its beak.](img/filefolk.jpg)](https://imjimil.github.io/filefolk/)

# Filefolk

A fast file manager for the Mac. Your Mac, OneDrive, iCloud and servers in one window, with the tabs, address bar and shortcuts you know from Windows.

**[Download the latest version](https://github.com/imjimil/filefolk-updates/releases/latest)** or [see it in action](https://imjimil.github.io/filefolk/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/fast-dark.webp">
  <img src="img/fast-light.webp" alt="Filefolk showing a folder with 100,000 photos, with iCloud Drive, Dropbox and OneDrive in the sidebar.">
</picture>

## What it does

- **Fast.** A folder with 100,000 files opens in about a sixth of a second on an Apple silicon Mac.
- **Cut and paste.** `Ctrl+X`, `Ctrl+V`, `F2` and `Delete` do what you expect. `Ctrl` and `⌘` work the same.
- **Two panes and tabs.** Copy from one side to the other with `Alt+C`.
- **Go anywhere by typing.** `Ctrl+P` finds folders, files, commands and settings.
- **Cloud and servers.** OneDrive, Dropbox, Google Drive, iCloud Drive, SFTP, S3 storage, Windows PCs and NAS drives.
- **Sync, archives, renaming many files, finding duplicates,** and undo for almost everything.

## Install

1. Download the `.dmg` from the [latest release](https://github.com/imjimil/filefolk-updates/releases/latest) and open it.
2. Drag Filefolk onto Applications, and open it from there.

Or in Terminal:

```sh
curl -fsSL https://imjimil.github.io/filefolk/install.sh | sh
```

The script checks that Apple notarized the download and that Filefolk's developer signed it before it installs anything. You can [read it first](https://imjimil.github.io/filefolk/install.sh).

Needs macOS 15 or later, on Apple silicon or Intel. From 0.9.4 on, Filefolk can look for new versions by itself, and asks before it installs one.

## Good to know

Cloud drives and servers are the young part. iCloud Drive was tested with real files. OneDrive, Dropbox and Google Drive haven't been fully checked yet, SFTP and S3 only with servers on the same Mac, and Windows PCs and NAS drives not with real ones. Start with files you can spare.

## Help

[Guide](https://imjimil.github.io/filefolk/guide/) | [What's new](https://imjimil.github.io/filefolk/whats-new/) | [Support](https://imjimil.github.io/filefolk/support/) | [Privacy](https://imjimil.github.io/filefolk/privacy/) | [Terms](https://imjimil.github.io/filefolk/terms/)

This repository has the downloads and the list the app reads when it looks for updates. It has no source code.
