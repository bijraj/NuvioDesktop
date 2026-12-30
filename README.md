<div align="center">

  <img src="https://nuvio.tv/assets/nuvio-app-logo-wordmark.webp" alt="Nuvio" width="320" />

  <p>
    A free, open-source media app for Windows, macOS, and Linux.
    <br />
    Bring your own sources. Nuvio turns them into a library with artwork, ratings, subtitles, and your place saved on every screen.
  </p>

  [Website](https://nuvio.tv) · [GitHub releases](https://github.com/NuvioMedia/NuvioDesktop/releases/latest) · [Support Nuvio](https://nuvio.tv/support)

</div>

## Watch Party fork

Download the [Linux Flatpak or DEB](https://github.com/bijraj/NuvioDesktop/actions/workflows/watch-party-linux.yml) or the [Windows portable ZIP](https://github.com/bijraj/NuvioDesktop/actions/workflows/watch-party-windows.yml). Both target x86-64. The Linux packages use the upstream application identity. On Windows, extract the whole ZIP before running `Nuvio.exe`. Existing desktop profiles may be reused.

Sign in to GitHub and open a successful **watch-party** run. Its **Artifacts** section contains the builds from this fork. The release links elsewhere in this README lead to upstream Nuvio.

1. On the sign-in screen, select **⋮ → Connect to custom server** and review the server address. Use the same trusted server on every device. Switching servers signs you out of the current account.
2. Sign in with separate accounts for independent viewers. Start an add-on video in the built-in player, then choose **Watch party → Start watch party**.
3. Open **Settings → Watch party** on the other device, enter the six-character code and select a matching source. Each viewer normally plays their own copy. Leave **Share my stream** off for private sources.
4. Try play, pause and seek, then end the room from the host.

The server must advertise `capabilities.watch_party` at `/.well-known/nuvio` and provide the party RPCs and private realtime channels. After a server upgrade, reopen the app to refresh support. This fork verifies the same backend address and public key before enabling previously hidden controls. It also avoids resending another member’s playback changes and filters URL-shaped add-on IDs from room metadata.

## Get Nuvio Desktop

Download the latest build from [GitHub Releases](https://github.com/NuvioMedia/NuvioDesktop/releases/latest).

- Windows: MSI installer
- macOS: DMG installer
- Linux: DEB, RPM, Flatpak, or AppImage

## Build from source

```bash
git clone https://github.com/NuvioMedia/NuvioDesktop.git
cd NuvioDesktop
```

### Run the app

```bash
./gradlew :composeApp:run
```

On Windows PowerShell:

```powershell
.\gradlew.bat :composeApp:run
```

### Package the app

Build a release package for the current host:

```bash
./gradlew :composeApp:packageReleaseDistributionForCurrentOS
```

For platform-specific packaging:

Windows PowerShell:

```powershell
.\gradlew.bat :composeApp:packageReleaseMsi --rerun-tasks
```

macOS:

```bash
./scripts/build-macos-release-dmgs.sh --package-only
```

Linux:

```bash
./gradlew :composeApp:packageReleaseDeb
```

The shared app is built with Kotlin Multiplatform and Compose Multiplatform.

## License

[GNU General Public License v3.0](./LICENSE)
