# BoomerangFoo Shader Pack – Frame Limiter Patch

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0284c7?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-db2777?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-ea580c?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-2563eb?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-e11d48?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

**Author:** AshKingExpiate
**Category:** Games, Trainers & Mods

---

## Overview

The Frame Limiter Patch is an open‑source add‑on for the BoomerangFoo shader pack. It introduces a configurable frame‑rate cap that helps improve stability and performance across a wide range of GPUs. By preventing the shader pack from exceeding the display’s refresh capabilities, the patch reduces stutter and lowers power consumption while preserving visual fidelity.

---

## Features

- **Adjustable frame‑rate limit** – Set a maximum FPS that matches your monitor or personal preference.
- **Broad GPU compatibility** – Tested on Nvidia, AMD, and Intel graphics drivers.
- **Low overhead** – Minimal impact on rendering speed; the patch only intervenes when the frame rate exceeds the chosen limit.
- **Open‑source** – Fully transparent code that can be audited, forked, and contributed to.
- **Easy integration** – Works with the existing BoomerangFoo shader pack without needing to modify original files.

---

## Installation

1. **Download** the latest release from the page below.
2. Extract the archive into the root folder of your BoomerangFoo shader pack.
3. Open `` (included) with a text editor and set the desired `max_fps` value (e.g., `60`).
4. Launch your game; the patch will automatically apply the limit.

---

# Maximum frames per second (0 = disabled)
max_fps = 60
```

- Set `max_fps` to `0` to disable the limiter.
- Choose any integer value up to the monitor’s refresh rate.

---

## Contributing

Contributions are welcome! If you find a bug or have an enhancement idea:

1. Fork the repository.
2. Create a new branch for your changes.
3. Submit a pull request with a clear description of the modification.

Please follow the existing coding style and include appropriate tests where applicable.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Download / Get Started

<div style="text-align: center; margin: 20px 0;">
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank" style="display: inline-block; background:#28a745; color:#fff; padding:12px 24px; border-radius:6px; text-decoration:none; font-weight:bold;">
    Download & Install
 </a>
</div>

---

*Happy gaming!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```