# Timeline Desktop Releases

This repository hosts the official releases of **Timeline Desktop**, a cross-platform desktop application for creating and editing timeline documents.

## Download

Go to the [Releases](https://github.com/Tomoki-Sugihara/timeline-releases/releases) page and download the latest version for your platform:

| Platform | File |
| --- | --- |
| macOS | `.dmg` |
| Windows | `-setup.exe` |
| Linux | `.AppImage` / `.deb` / `.snap` |

## Installation

### macOS

1. Download the `.dmg` file
2. Open it and drag **Timeline Desktop** into the Applications folder
3. On first launch, right-click the app and select "Open" to bypass Gatekeeper (the app is not notarized yet)

### Windows

1. Download the `-setup.exe` file
2. Run the installer and follow the prompts

### Linux

**AppImage:**
```bash
chmod +x Timeline-Desktop-*.AppImage
./Timeline-Desktop-*.AppImage
```

**Debian/Ubuntu:**
```bash
sudo dpkg -i timeline-desktop-*.deb
```

## File Association

Timeline Desktop registers the `.timeline` file extension. After installation, you can double-click any `.timeline` file to open it directly in the app.

## Source Code

The source code for Timeline Desktop is maintained in the [main repository](https://github.com/Tomoki-Sugihara/timeline).

## License

See the [main repository](https://github.com/Tomoki-Sugihara/timeline) for license information.
