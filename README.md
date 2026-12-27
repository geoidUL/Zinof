<div align="center">

# ✦ Z I N O F
### Cosmic live wallpapers for KDE Plasma 6

**Bring a little universe to your desktop.**

![Version](https://img.shields.io/badge/version-1.3-7c3aed?style=for-the-badge)
![Desktop](https://img.shields.io/badge/desktop-KDE%20Plasma%206-0ea5e9?style=for-the-badge)
![Language](https://img.shields.io/badge/interface-English-64748b?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)

*Four animated cosmic scenes. Your own video and GIF wallpapers. A native Plasma experience.*

</div>

---

## 🌌 About Zinof

**Zinof** is a live-wallpaper experience for **KDE Plasma 6**. It combines a native Plasma wallpaper plugin with a lightweight desktop manager, giving you animated procedural scenes and a simple way to add your own media.

The wallpaper is hosted by Plasma itself. The Zinof manager is only needed when you want to browse scenes, import media, or change settings — close the manager and its process exits. There is no system-tray resident and no manager auto-start entry.

## ✨ Highlights

| Feature | What it does |
| --- | --- |
| **Native Plasma 6 plugin** | Renders the wallpaper directly inside the KDE desktop shell. |
| **Four cosmic scenes** | Choose from procedural space-inspired animations. |
| **Personal media library** | Import video, GIF, or WebP wallpaper files. |
| **Efficiency-first defaults** | Starts at 24 FPS and 65% particle density. |
| **Visibility-aware animation** | Scene timers and media playback stop when the wallpaper item is hidden. |
| **On-demand manager** | No tray icon, no login auto-start, and no manager left running after its window closes. |
| **Single-window installer** | Installs, launches, and uninstalls Zinof from one graphical utility. |
| **English UI** | Installer, manager, and plugin settings use English. |

## ☄️ The built-in scenes

<table>
  <tr>
    <td width="50%">
      <h3>01 · Perseids</h3>
      A meteor shower crossing a deep night sky, with bright trails and drifting stars.
    </td>
    <td width="50%">
      <h3>02 · Drifting Nebula</h3>
      Layered cosmic clouds in cyan, violet, and magenta, with parallax stars.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>03 · Planetary Horizon</h3>
      A curved planetary horizon, atmospheric glow, a ringed moon, and passing comets.
    </td>
    <td width="50%">
      <h3>04 · Event Horizon</h3>
      A black hole surrounded by an accretion disk and spiraling particles.
    </td>
  </tr>
</table>

## 🎞️ Bring your own wallpapers

Use the Zinof manager to import your own animated media. Supported file extensions are:

- **Video:** `.mp4`, `.webm`, `.mkv`, `.mov`
- **Animated images:** `.gif`, `.webp`

Imported files are copied into Zinof's wallpaper library, so the original file can be moved after import. Actual video playback depends on the codecs and Qt Multimedia backend available on your Linux distribution. GIF playback is handled by Qt Quick. For video on Arch-based systems, the installer prepares the Qt 6 Multimedia packages listed below.

## ⚡ Designed to stay light

Zinof uses conservative defaults intended to reduce unnecessary rendering work:

| Setting | Default |
| --- | ---: |
| Procedural scene frame-rate limit | **24 FPS** |
| Particle / star density | **65%** |
| Video audio | **Muted** |
| Manager at login | **Off** |
| System tray process | **None** |

The wallpaper plugin pauses its procedural scene timers when the wallpaper item is not visible. GIF playback is stopped while hidden, and the video layer is unloaded when inactive. Actual CPU, GPU, and memory use varies with the selected scene, display resolution, graphics drivers, media codec, and hardware; Zinof does not promise a fixed resource figure.

> **The live wallpaper does not depend on the manager staying open.** Plasma loads the wallpaper plugin and stores its selected wallpaper configuration. After setup, the active wallpaper is managed by Plasma across logins and restarts.

## 🚀 Installation

### Recommended: graphical installer

1. Extract the ZIP archive.
2. Open a terminal in the extracted `zinof-v1.3` folder.
3. Make the installer executable and launch it:

   ```bash
   chmod +x install-gui.sh
   ./install-gui.sh
   ```

4. In **Zinof Setup**, leave the desired components selected and click **Install Zinof**.
5. Approve the system authorization prompt if the installer needs to add missing packages.

The graphical installer can install the Plasma wallpaper plugin and desktop manager, apply the Perseids scene, create an optional Desktop shortcut, show the installation log, launch Zinof, and uninstall it.

### Terminal installation

For a standard installation with the low-resource Perseids scene applied:

```bash
chmod +x install.sh
./install.sh --apply-default
```

Available options:

| Option | Description |
| --- | --- |
| `--no-plugin` | Install the desktop manager without the Plasma wallpaper plugin. |
| `--no-manager` | Install only the native Plasma wallpaper plugin. |
| `--desktop-shortcut` | Also create a shortcut in `~/Desktop`, when that directory exists. |
| `--apply-default` | Apply the Perseids scene after installation. |
| `--no-deps` | Disable automatic installation of missing runtime dependencies. |
| `--quiet` | Show warnings and errors only. |
| `--help` | Display installer help. |

Do **not** run the installer as root. Zinof installs application files into your home directory and requests administrator authorization only when system packages are required.

## 📦 Requirements & dependency setup

- **Desktop:** KDE Plasma 6 (Qt 6).
- **Manager:** Python 3 and PySide6 or PyQt6.
- **Graphical installer:** Python 3 and Tkinter.
- **Video wallpapers:** the Qt 6 Multimedia QML module and a compatible multimedia backend.
- **Instant wallpaper activation:** a D-Bus utility such as `qdbus6` or `gdbus` is recommended.

### Arch Linux / CachyOS

When the required packages are missing, the installer requests graphical authorization and installs:

```text
pyside6
qt6-tools
qt6-multimedia
qt6-multimedia-ffmpeg
```

These provide the PySide6 manager runtime, Qt tools including `qdbus6`, and the Qt multimedia components used for video wallpaper playback. Application files remain in your home directory; only system dependencies are installed system-wide.

### Other Linux distributions

The installer first checks for a usable system PySide6 or PyQt6 runtime. If neither is available, it attempts to create a private Python virtual environment under `~/.local/share/zinof/venv` and install PySide6 there. This requires Python virtual-environment support and an internet connection.

The portable Python fallback does **not** guarantee that your distribution's Qt Multimedia QML runtime is installed. You may need to install the matching Qt 6 Multimedia package from your distribution for video wallpapers. The graphical installer launcher also attempts to install Tkinter on supported package-manager setups; otherwise install your distribution's Python Tk package and run `./install-gui.sh` again.

## 🖥️ Using Zinof

- Open **Zinof** from the KDE application menu, or run `~/.local/bin/zinof`.
- Choose one of the four built-in scenes, or import a media wallpaper.
- Adjust animation speed, frame-rate limit, particle density, playback, and fill mode.
- Select **Apply to desktop** to activate your choice.
- Close the manager when you are done. The live wallpaper continues inside Plasma.

To pin the manager to the taskbar, open it once, right-click its icon in the KDE Task Manager widget, and select **Pin to Task Manager**. Zinof itself does not create a tray icon or a background login process.

If you did not apply a scene during installation, open the desktop wallpaper configuration, select **Zinof Live Wallpaper**, and choose the scene or media you want to use.

## 🧹 Uninstallation

Use **Uninstall Zinof** in the graphical setup utility, or run:

```bash
./uninstall.sh
```

To remove Zinof but preserve your imported wallpaper files:

```bash
./uninstall.sh --keep-wallpapers
```

The uninstaller removes the Plasma plugin, manager, launcher, application-menu entry, icon, and any legacy Zinof autostart entry. When possible, it switches the desktop back to the standard image wallpaper before removing the plugin.

## 📁 Where files are installed

| Component | Location |
| --- | --- |
| Plasma 6 wallpaper plugin | `~/.local/share/plasma/wallpapers/org.geoidul.zinof/` |
| Manager, settings, and imported wallpapers | `~/.local/share/zinof/` |
| Application launcher | `~/.local/bin/zinof` |
| KDE application-menu entry | `~/.local/share/applications/zinof.desktop` |
| Application icon | `~/.local/share/icons/hicolor/scalable/apps/zinof.svg` |
| Manager autostart | **Not created** |

## 🛠️ Troubleshooting

**The installer window does not open**

Make sure Python 3 and Tkinter are available, then run the launcher from a terminal to see any error:

```bash
python3 -c 'import tkinter; print("Tkinter is ready")'
./install-gui.sh
```

**The manager does not launch**

Run `~/.local/bin/zinof` from a terminal. If the Qt runtime is missing, run the installer again and allow it to prepare the dependencies. The manager requires PySide6 or PyQt6.

**The wallpaper type is not listed in Plasma**

Confirm that you are using KDE Plasma 6, then sign out and back in or restart Plasma after installation. You can also refresh KDE's service cache with:

```bash
kbuildsycoca6 --noincremental
```

**A video wallpaper shows a multimedia error**

Install your distribution's Qt 6 Multimedia QML package and a supported media backend. On Arch-based systems, check that `qt6-multimedia` and `qt6-multimedia-ffmpeg` are installed.

**The wallpaper is not applied immediately**

Make sure a D-Bus helper (`qdbus6`, `qdbus-qt6`, `qdbus`, or `gdbus`) is available. You can also select **Zinof Live Wallpaper** manually in Plasma's desktop wallpaper settings.

## 🧩 Project layout

```text
zinof-v1.3/
├── assets/                 # Application icon and desktop entry template
├── manager/                # Python desktop manager and Plasma bridge
├── wallpaper-plugin/       # Native KDE Plasma 6 wallpaper plugin
│   └── contents/
│       ├── config/         # Plasma configuration schema
│       └── ui/             # QML interface, scenes, and media layer
├── install-gui.sh          # Graphical installer launcher
├── installer_gui.py        # Single-window installer interface
├── install.sh              # Installation engine
├── uninstall.sh            # Uninstaller
├── run-zinof.sh             # Desktop manager launcher
├── LICENSE                 # MIT License
└── README.md                # Project documentation
```

## 📜 License

Zinof is released under the **MIT License**. See [`LICENSE`](LICENSE) for the complete license text.

Third-party libraries, KDE Plasma, Qt, and multimedia components remain subject to their own licenses and terms.

---

<div align="center">

**ZINOF · VERSION 1.3**  
*Made for KDE Plasma 6. Built for your desktop. Inspired by the cosmos.*

</div>
