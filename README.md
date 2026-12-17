# Interactive ASCII Black Hole — Lively Wallpaper

![Interactive ASCII Black Hole Preview](thumbnail.png)

An interactive 3D Schwarzschild black hole wallpaper rendered in real-time ASCII using WebGL2, built specifically for **Lively Wallpaper**. Features relativistic gravitational lensing, Doppler beaming, polar gamma-ray jets, a toggleable Milky Way galaxy line backdrop, cursor hover ASCII dispersion physics, and full live customization inside Lively.

---

## Screenshots

More full-resolution (`1920×1080`) marketing & showcase screenshots are available in the [`ss/`](ss) folder:

| Cosmic Silver (Default) | Gargantua Gold |
| :---: | :---: |
| ![Cosmic Silver](ss/01-cosmic-silver-default.png) | ![Gargantua Gold](ss/02-gargantua-gold.png) |
| **Relativistic Fire** | **Quasar Blue (`Matrix` ASCII)** |
| ![Relativistic Fire](ss/03-relativistic-fire.png) | ![Quasar Blue Matrix](ss/04-quasar-blue-matrix.png) |
| **Nebula Violet (Hover Dispersion)** | **Luminet B&W (`Stipple`)** |
| ![Nebula Violet Hover](ss/05-nebula-violet-hover-dispersion.png) | ![Luminet B&W](ss/06-luminet-bw-stipple.png) |

Also check out [`ss/07-event-emerald-blocks.png`](ss/07-event-emerald-blocks.png) for the **Event Emerald** palette with the **Blocks** ASCII character set and polar gamma-ray jets.

---

## How to Download & Use in Lively Wallpaper

1. **Download the Wallpaper `.zip`**
   - Go to the [**Releases**](https://github.com/Arnav-sys-29/ASCII-BLACKHOLE-INTERACTIVE-WALLPAPER/releases) page on GitHub.
   - Download the latest `.zip` file (e.g., `interactive-ascii-blackhole-wallpaper-v1.0.0.zip`) under **Assets**.
   - **Do not extract the `.zip` file** — Lively Wallpaper imports the `.zip` archive directly.

2. **Install into Lively Wallpaper**
   - Make sure you have [Lively Wallpaper](https://www.rocksdanister.com/lively/) installed on Windows.
   - Open **Lively Wallpaper**.
   - Click the **`+`** (**Add Wallpaper**) button in the left/top bar.
   - Click **Browse** (or **Choose a file**) and select the downloaded `.zip` file.
     *(Tip: You can also drag and drop the `.zip` file directly into the Lively Wallpaper window.)*
   - Wait a moment for Lively to import it, then select **Interactive ASCII Black Hole** in your library to set it as your desktop wallpaper.

3. **Customize Live Settings**
   - Right-click the **Interactive ASCII Black Hole** card in Lively's library and click **Customize** to adjust themes, ASCII detail, gravitational lensing, galaxy backdrop, camera behavior, and more in real time.

---

## Interactive Controls

| Input | Action |
| --- | --- |
| **Hover mouse** | Disperses nearby ASCII characters with interactive physics |
| **Click & drag** | Orbit in 3D around the black hole (quaternion trackball, gimbal-lock free) |
| **Scroll wheel / Pinch** | Zoom in and out (`0.55x` – `2.35x`) |
| **Double-click** or **`R`** key | Smoothly reset the camera to the default viewing angle |

---

## Customization Options (Lively Customize Menu)

- **Appearance & ASCII**
  - **Color Theme:** `Cosmic Silver`, `Relativistic Fire`, `Luminet B&W`, `Gargantua Gold`, `Quasar Blue`, `Nebula Violet`, `Event Emerald`
  - **ASCII Character Set:** `Stipple`, `Matrix`, `Blocks`, `Minimal`
  - **ASCII Detail** (`6` – `12`) & **Hover Dispersion** (`0.0` – `2.5`)
- **Galaxy Line Image**
  - **Show Galaxy Line Image** (On/Off), **Angle** (`-180°` to `+180°`), **Scale**, and **Brightness**
- **Black Hole & Jets**
  - **Polar Gamma-Ray Jets** (On/Off), **Jet Intensity**, **Event Horizon Size**, **Accretion Disk Size**, **Disk Brightness**, **Plasma Turbulence**, **Photon Ring Glow**, **Doppler Beaming**, and **Gravitational Lensing**
- **Motion & Camera**
  - **Disk Spin Direction** (`Counter-Clockwise` / `Clockwise`), **Disk Spin Speed**, **Auto Camera Orbit**, **Camera Orbit Speed**, **Default Tilt**, **Default Pitch**, **Default Zoom**, **Auto-Reset View** (`3 Seconds`, `5 Seconds`, `10 Seconds`, `Off`), and **Reset View** button
- **Deep Space Backdrop**
  - **Ambient Nebula Glow**, **Star Density**, and **Distant Galaxies**

---

## Requirements & Architecture

- **Windows + Lively Wallpaper** (`AppVersion` `2.1.0.0`+ with WebView2 / WebGL2 hardware acceleration enabled).
- **100% Offline Ready:** The Milky Way galaxy texture is embedded directly inside `index.html` as a data URI, avoiding external network dependencies or `file://` CORS issues in WebView2.

### Repository Files

| File | Description |
| --- | --- |
| [`index.html`](index.html) | Self-contained WebGL2 shaders, ASCII grid renderer, and `livelyPropertyListener` integration |
| [`LivelyInfo.json`](LivelyInfo.json) | Wallpaper metadata for Lively Wallpaper |
| [`LivelyProperties.json`](LivelyProperties.json) | Customize panel UI controls and default values |
| [`thumbnail.png`](thumbnail.png) | Wallpaper library preview thumbnail (`1280x720`) |
| [`galaxy_line.png`](galaxy_line.png) | Feathered reference copy of the Milky Way galaxy line image |
| [`README.txt`](README.txt) | Offline package import & usage notes |
| [`LICENSE`](LICENSE) | MIT License |
| [`COPYRIGHT.txt`](COPYRIGHT.txt) | Copyright notice and attribution details |

---

## License & Copyright

Copyright © 2026 **Arnav Srivastava** ([@Arnav-sys-29](https://github.com/Arnav-sys-29)).  
Released under the [MIT License](LICENSE). See [COPYRIGHT.txt](COPYRIGHT.txt) for additional notice details.
