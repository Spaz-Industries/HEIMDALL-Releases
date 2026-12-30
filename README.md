# HEIMDALL — Simulation Control Manager

![HEIMDALL — Simulation Control Manager](assets/heimdall-banner.png)

**HEIMDALL** is a Windows desktop controller configuration, live input testing, and VR kneeboard manager for flight simulators (successor to DCS-IPIA).

👉 **[Download the Latest Release](https://github.com/Spaz-Industries/HEIMDALL-Releases/releases/latest)**  
👉 **[Report a Bug or Request Hardware / Sim Support](https://github.com/Spaz-Industries/HEIMDALL-Releases/issues)**

---

## Highlights

- **6 Simulators in One App:**
  - **DCS World** (modules, UI Layer, Fly Now! & Clear, OvGME package export, portable snapshots)
  - **Falcon BMS 4.38** (multi-airframe `f16` / `f15c` / custom, native `SimHotasPinkyShift` DX Shift authoring, live shifted input testing, TM MFD Primary outer / Shifted inner rings, guarded snapshot export)
  - **Microsoft Flight Simulator 2020 (MSFS 2020)** (native XML & bulk `wgs` folder import, axis curve editing)
  - **Elite Dangerous** (`.binds` authoring, controller identification, replace/add/remove workflows)
  - **War Thunder** & **Star Wars: Squadrons**
- **Interactive Controller Diagrams:** Click or drag-and-drop commands directly onto realistic hardware artwork (Thrustmaster AVA/Warthog F-16C, Viper TQS + Mission Pack, TM Cougar MFDs, WINCTRL ViperAce ICP, WINCTRL PTO2, TM T-Pendular Rudder, and more).
- **Live Input Testing:** Press buttons, flip switches, or move axes (including Falcon BMS DX Pinky Shift) and watch them highlight live with resolved commands and copyable event logs.
- **VR-Ready Kneeboards:** Render crisp, high-contrast, zoomed split VR kneeboards (`Single`, `AutoSplit`, `TopBottom`, `LeftRight`) with Dark Cockpit Contrast, custom callout labels, and Search & Replace (plain text & regex).
- **"Program Me" Auto-Mapping:** Deterministic one-click binding proposals for supported HOTAS hardware with a draft-only conflict preview before anything is saved.
- **Safe Draft Workflow:** Nothing touches your simulator files until you explicitly **Save** and **Export** (or **Fly Now!** in DCS).

---

## Free Edition vs. Premium

- **Free Edition:** Supports **DCS World** with the reviewed Thrustmaster catalog, fixed Navy-Amber appearance, and free interactive guided training walkthroughs (**Help → Training / Guided workflows…**). No account, checkout, or subscription required.
- **Premium / Owner Edition:** Unlocks additional simulators (Falcon BMS, MSFS 2020, Elite Dangerous, War Thunder, Star Wars: Squadrons), additional hardware, live input testing, and appearance customization. Customer Premium availability and pricing are TBA.

---

## Installation & Verification (Windows x64)

1. Go to **[Releases](https://github.com/Spaz-Industries/HEIMDALL-Releases/releases/latest)** and download either:
   - **`HEIMDALL_vX.Y.Z.W_setup.exe`** — Standard Windows installer (no administrator privileges required; preserves your existing user data and settings on upgrade).
   - **`HEIMDALL_vX.Y.Z.W_win-x64.zip`** — Portable archive (extract and run `Heimdall.exe`).
2. *(Optional)* Verify the download against `SHA256SUMS.txt` in PowerShell:
   ```powershell
   Get-FileHash .\HEIMDALL_vX.Y.Z.W_setup.exe -Algorithm SHA256
   ```
3. Back up your simulator bindings before deploying any exported profile.

---

## Feedback & Support

Found a bug, want to share your HOTAS setup, or need support for a specific controller or aircraft?
- Open an issue in **[Issues](https://github.com/Spaz-Industries/HEIMDALL-Releases/issues/new/choose)** with your HEIMDALL version, simulator, and controller model.
