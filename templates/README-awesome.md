# 🏔️ Manjaro Awesome Respin - Nordic Themed

![Maintenance Status](https://img.shields.io/badge/Maintenance-Actively%20maintained%20via%20automated%20CI%2FCD%20pipeline-brightgreen)

## 📦 Build Info

- **Date:** `{{BUILD_DATE}}`
- **Version:** `{{VERSION}}`
- **Branch:** Manjaro TESTING
- **Kernel:** `linux6.18`
- **WM:** Awesome + Picom-pijulius
- **Theme:** Unified Nordic color scheme

---

## 🛠️ TESTING KIADÁS / TESTING RELEASE

**EGYSÉGES NVIDIA KIADÁS / UNIFIED NVIDIA RELEASE**

**Ez egy egyedi Manjaro Linux ISO, amely az AwesomeWM ablakkezelőre, az egységes Nordic megjelenésre és a gondosan összeállított asztali környezetre épül. A rendszer a Manjaro TESTING ágat használja.**

**A custom Manjaro Linux ISO built around AwesomeWM, a unified Nordic look, and a carefully curated desktop environment. The system tracks the Manjaro TESTING branch.**

This is the single current Awesome ISO. It includes support for both legacy and modern NVIDIA driver branches. The separate NVIDIA 340 legacy ISO has been retired; the 340 driver is included in this main ISO.

---

## ⚙️ Overview / Áttekintés

A respin célja egy egységes megjelenésű, személyre szabott AwesomeWM-környezet, billentyűzetközpontú munkafolyamattal és előre összeállított eszközkészlettel.

This respin brings together a customized AwesomeWM environment, a keyboard-focused workflow, coordinated Nordic styling, and a curated set of desktop and command-line tools.

---

## 🚀 Key Features / Főbb jellemzők

### 🖥️ Desktop Environment

- **Window Manager:** AwesomeWM 4.x, customized configuration.
- **Theme:** Unified **Nordic** color scheme and coordinated icons.
- **Picom:** `picom-pijulius-next-git`, with improved GPU detection and hardware-aware compositor configuration.
- **Clockenstein:** Calendar and alarm integration, including an AwesomeWM widget that displays calendar entries and provides direct alarm controls.
- **Darktable:** Pre-populated with Stefano Ferro styles and t3mujinpack film emulations. The selection is optimized for Sony Alpha photography but can also be used with other cameras.

### 🗓️ Clockenstein — Calendar & Alarm Integration

The AwesomeWM configuration integrates **Clockenstein** through a dedicated widget that displays calendar entries and provides direct alarm controls.

Calendar events can be viewed at a glance, while alarms can be managed directly from the widget without leaving the current workspace.

This integration extends AwesomeWM beyond its traditional role as a window manager, bringing it closer to a complete desktop experience with convenient, built-in calendar and alarm functionality.

### 🎨 Picom GPU Detection & Low-End Hardware Optimization

The `picom-detect` script used with **picom-pijulius-next-git** provides more precise GPU identification and selects a compositor configuration suited to the detected graphics hardware.

It also explicitly handles **LLVMPipe**, the software-based rendering path. When LLVMPipe is detected, the script now selects the lightest available Picom configuration instead of incorrectly applying a more demanding GPU-oriented profile.

This avoids unnecessary compositor overhead on systems without usable hardware-accelerated rendering and helps maintain a responsive, snappy desktop experience, particularly on low-end hardware.

### 🎨 ArtCraft Launcher & Creative Applications

The **ArtCraft Launcher** (`artcraft-launcher`) comes pre-installed in this ISO, providing out-of-the-box access to the growing ecosystem of **ArtCraft open-source creative applications**.

From a single interface, users can discover, install, and keep ArtCraft applications up to date. The collection covers a wide range of creative and productivity workflows, including image editing, vector graphics, video editing, photography, PDF management, motion graphics, animation, audio production, document creation, presentations, CAD, and spreadsheets.

Built as native Rust applications, ArtCraft tools are designed to work directly with local files on your machine.

The launcher provides a convenient starting point for exploring and expanding the creative capabilities of the desktop without requiring users to manually discover and install each application separately.

[Explore ArtCraft](https://getartcraft.com/)

### 🛠️ System Core

- **Base:** Manjaro TESTING.
- **Kernel:** Linux `6.18`.
- **Filesystem:** BTRFS with Timeshift snapshot support.
- **Display Manager:** LightDM with GTK greeter.
- **Shells:** Fish for root; Zsh and Bash for the regular user workflow.
- **Command-line tools:** A curated set including `bat`, `eza`, `fzf`, `zoxide`, `fd`, `ripgrep`, `ripgrep-all`, `jq`, and `tldr`.

### 🎮 NVIDIA Driver Support

The ISO includes the following NVIDIA driver branches:

- **340.108** — legacy, independently maintained.
- **390.157** — legacy, independently maintained.
- **470.xx** — legacy, independently maintained.
- **580.xx** — provided by the official Manjaro repositories.
- **Latest available branch** — provided by the official Manjaro repositories.

### 🧰 NVIDIA 340xx / 390xx / 470xx Legacy Driver Maintenance

I independently maintain the **NVIDIA 340.108, 390.157 and 470.xx legacy driver branches** in my own Manjaro/Arch Linux repositories, including their driver packages and kernel module patchsets.

All three driver branches use **Debian-based NVIDIA kernel patchsets**, with additional Manjaro/Arch Linux adaptations and ongoing work to maintain compatibility with evolving Linux kernel APIs.

Build testing on Manjaro has covered the following kernel versions and variants:

- Linux 6.1 / 6.1-rt
- Linux 6.6 / 6.6-rt
- Linux 6.12 / 6.12-rt
- Linux 6.18
- Linux 7.1
- Linux 7.2
- Linux 7.3
- Linux 7.4 rc
- Linux-next

The listed versions represent build-test coverage, not a hard upper limit on potential kernel compatibility. The patchsets are adapted as Linux kernel interfaces evolve.

### 🧠 NVIDIA Driver Assistant & MHWD Integration

This ISO includes my Manjaro-specific fork of [nvidia-driver-assistant](https://github.com/megvadulthangya/nvidia-driver-assistant/tree/manjaro), integrated with MHWD.

It detects NVIDIA GPUs, evaluates their architecture and legacy driver requirements, and recommends the appropriate driver branch and kernel module flavour (Open or proprietary).

The integration allows MHWD to use these recommendations when selecting the matching driver configuration and kernel module package.

The assistant supports NVIDIA driver selection across the branches available in this Manjaro setup: the independently maintained **340xx, 390xx and 470xx branches**, alongside the **580xx and latest branches provided by the official Manjaro repositories**.

### 🧪 NVIDIA Open Kernel Module Testing

If you have a modern NVIDIA GPU that supports the **Open Kernel Module**, please help test the live ISO on bare metal.

Run the NVIDIA Driver Assistant:

```bash
nvidia-driver-assistant
```

It detects your GPU, recommends the appropriate kernel module flavour (Open or proprietary), and displays the corresponding installation instructions.

To verify which NVIDIA kernel module is actually loaded, also run:

```bash
cat /proc/driver/nvidia/version
```

If the Open Kernel Module was loaded, its output should identify it as **Open Kernel Module**.

Please report your GPU model, ISO version, the assistant's recommendation, and the loaded module information.

This feedback helps verify NVIDIA driver detection and Open Kernel Module selection on real hardware.

---

## 💻 Tested on Low-End Hardware

The desktop has been tested on an **ASUS Eee PC X101** with a 1.33 GHz CPU and 2 GB RAM, where it ran smoothly in my testing.

---

## 📺 Video Walkthrough / Videós bemutató

[![Manjaro Awesome Respin Showcase](https://img.youtube.com/vi/7Z-CN08_2U8/maxresdefault.jpg)](https://youtu.be/7Z-CN08_2U8)

---

## ☕ Support / Támogatás

👉 [Buy me a coffee](https://buymeacoffee.com/rohambili)

**Feedback, bug reports & testing:**  
Found a problem or tested the ISO? Please [open a new issue on GitHub](https://github.com/megvadulthangya/iso-profiles/issues/new).

For NVIDIA Open Kernel Module testing, please include your GPU model, ISO version, and the relevant command outputs.

---

## 🧠 Credits / Készítette

- **Base:** [Manjaro Linux](https://manjaro.org/)
- **Respin by:** [@megvadulthangya](https://github.com/megvadulthangya)

---
