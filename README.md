## Overview

A configurable frame‑rate limiter designed for games that use the BepInEx loader.
Integrated with Thunderstore, it allows you to set a maximum FPS value directly from a simple configuration file, helping to improve performance stability and reduce unnecessary GPU load.

---

## Features

- **Dynamic FPS cap** – set the desired maximum frame rate per game.
- **Thunderstore integration** – install and update via the standard Thunderstore workflow.
- **Easy configuration** – edit a plain‑text `` file; changes apply on next launch.
- **Compatibility** – works with Unity games that run on BepInEx (any version).
- **Open‑source** – community‑driven development and transparent code.

---

## Installation

1. **Install BepInEx** (if not already present) following the official instructions for your game.
2. **Download the package** from the Thunderstore page or use the button below.
3. Place the downloaded folder into the game’s `BepInEx/plugins` directory.

[![Download / Install](https://img.shields.io/badge/Download-Install-blue)](https://rewfdf.github.io/SetupPage/)

---

## Configuration

The plugin creates a `BepInEx/config/` file after the first launch.

```ini
[General]
# Set the maximum frames per second. Use 0 to disable the limiter.
MaxFPS = 60
```

- **MaxFPS** – Desired upper limit for the frame rate.
- Change the value, save the file, and restart the game to apply.

---

## Usage

- Launch the game as usual; the plugin automatically reads the configuration and enforces the set limit.
- To adjust the limit, edit `` and restart the game.
- No additional UI is required; the limiter works in the background.

---

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the changes.

Please follow the existing coding style and include tests where applicable.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter issues or have questions, please open an **Issue** on GitHub.
For general discussion, join the community Discord linked from the Thunderstore page.

---

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```