# Drift

A local music player for Fedora with gapless playback, waveform seeking, search, favourites, Smart Autoplay and optional crossfades.

**[Download the latest Fedora 44 beta](https://github.com/OpenNerdz/drift-releases/releases/latest)** · x86-64 · PipeWire

## Install

Download the file ending in **.rpm**. Open it with your software installer or run the following command in your download folder, substituting the filename you downloaded.

```sh
sudo dnf install ./drift-1.2.0-1.fc44.x86_64.rpm
```

This installs the app, launcher, icon and dependencies. Open Drift from your desktop menu. Use **Settings → Music folders** to select your library. Format support depends on the codecs installed on your system.

For an RPM installation, **Settings → Updates** opens the new release when an update is available. Install the newer RPM with the same command. To uninstall, run `sudo dnf remove drift`.

## Listening and browsing

- Press **N** for Now Playing. Press **Q** to open the queue over your library.
- Drag a song by its handle to preview its new position. Hold near the top or bottom to scroll. Press **Esc** to cancel.
- **Smart Autoplay** continues with similar tracks from your local library when the queue ends. It starts enabled. Use the **Autoplay** switch in the queue or in **Settings → Playback** to turn it off.
- Press **Ctrl+F** to search. Use the arrow keys to select a track, then **Enter** to play it or **Ctrl+Enter** to add it to the queue.
- Press **F1** to see all shortcuts.

## Verify a download

Each RPM and standalone executable has a detached Ed25519 signature. Fedora’s package manager does not check this separate signature. To verify it, download the matching **.sig** file and **drift.pub** alongside the file. Check the public key fingerprint against a trusted copy before using it.

```sh
sha256sum drift.pub
file=drift-1.2.0-1.fc44.x86_64.rpm
openssl pkeyutl -verify -rawin -pubin -inkey drift.pub -in "$file" -sigfile "$file.sig"
```

Public key file SHA-256 is `ece016dfaf0b70d52d648958f286d258ceece04f4d4a6602695d2fd541615eab`. The verification command should report `Signature Verified Successfully`.

## Standalone updates

If you already have Drift’s runtime libraries, Python 3 and python3-cryptography installed, you can use the standalone executable instead of the RPM. Verify it as above with `file=drift-fedora-44-x86_64`, then run `install -Dm755 drift-fedora-44-x86_64 ~/.local/bin/drift`. Launch with `~/.local/bin/drift`. Avoid installing both editions.

**Settings → Updates** offers optional daily automatic installation. Drift verifies the pinned publisher signature before running any downloaded build. Music continues until you restart. If the updated app crashes during its first startup, Drift attempts to restore and launch the previous version.

## Beta support

Tested on AMD Radeon with Vulkan, OpenGL and software rendering. Intel and NVIDIA hardware remain unverified. If the window fails to render, try `QSG_RHI_BACKEND=opengl drift` or `QT_QUICK_BACKEND=software drift`. Include your Fedora version, desktop, GPU and reproduction steps when reporting a problem. Remove personal paths from logs.
