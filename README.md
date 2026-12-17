<picture>
  <source media="(prefers-color-scheme: dark)" srcset="icon-dark.png">
  <img src="icon.png" alt="Daydrop icon" width="96" height="96">
</picture>

# Daydrop

A calm task manager built around My Day. Plan your day, organise lists and sync your tasks across devices, or work with them from the command line.

[Open Daydrop on the web](https://daydrop.ashternext.com) · [Download the latest release](https://github.com/ashternext/daydrop-releases/releases/latest) · [All releases](https://github.com/ashternext/daydrop-releases/releases)

| Platform | Download |
| --- | --- |
| macOS | Unzip the universal Mac build and move Daydrop to Applications, or use the install script below. Signed and notarized by Apple; runs on Apple silicon and Intel. |
| Android | Install the APK. It updates earlier versions in place. |
| Web | Use the hosted app above, or serve the extracted web ZIP at the root of an HTTPS site. |
| Command line | `daydrop` for macOS (Apple silicon, Intel), Linux (x64, Arm) and Windows (x64). Install it with the scripts below. |

Use the same account on every device.

## Install with a script

The scripts download the latest release, check it against the release's `SHA256SUMS` and install it.

**Mac app**, into `/Applications` (or `~/Applications`), then opens it:

```sh
curl -fsSL https://github.com/ashternext/daydrop-releases/releases/latest/download/install-mac.sh | sh
```

**Command line** on macOS and Linux, into `~/.local/bin` (set `DAYDROP_INSTALL_DIR` to change):

```sh
curl -fsSL https://github.com/ashternext/daydrop-releases/releases/latest/download/install.sh | sh
```

**Command line** on Windows, in PowerShell, into `%LOCALAPPDATA%\Programs\daydrop` and onto your `PATH`:

```powershell
irm https://github.com/ashternext/daydrop-releases/releases/latest/download/install.ps1 | iex
```

## The `daydrop` command line

`daydrop` does everything the app does: read My Day and your lists, add, change, reorder and finish tasks, plan the day, and manage steps and lists.

```sh
daydrop login
daydrop add-task --title "Buy milk" --my-day --due tomorrow
daydrop help
```

`daydrop login` opens Daydrop's sign-in page in your browser; your password never goes to the command line. The session is kept in your system's credential store (macOS Keychain, libsecret, Windows Credential Manager). `daydrop <command> --help` shows a command's options, and `--json` prints the raw answer for scripts.

## Checksums and signing

Each release includes notes and a `SHA256SUMS` file covering every download. Use the APK, ZIPs and binaries from the release assets: GitHub's automatic source archives contain only the contents of this downloads repository.

The public Android builds use the following SHA-256 certificate fingerprint.

`042054b837ac3d9e7c606408c7c8b7b132847f76a8465b6cf0969be0a3e25e86`

© 2026 AshterNext
