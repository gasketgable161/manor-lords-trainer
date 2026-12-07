![Manor Lords](./assets/hero.svg)

### [**📘 Manor Lords (v3.1.4) Quickstart & Release Manifest (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# Manor Lords — Campaign Save Manager & Hotkey Suite (v3.1.4 · Windows 10/11 x64)

> Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Manor Lords** (`v3.1.4`).

> **🚀 Precompiled Windows x64 Build (`v3.1.4`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `manor-lords-win64-v3.1.4-x64.zip` (`SHA-256: a0717d7fc54ecc88...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Manor Lords` (`manor-lords-win64`) |
| **Version** | `v3.1.4` (Build `0xD2393E`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `manor-lords-win64-v3.1.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `a0717d7fc54ecc88d28cac31...` |
| **License** | `BSD-3-Clause` |

---

## Configuration & Save Modules (`Manor Lords` v3.1.4)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./config/` |

---

## Default Configuration Profile (`./config/manor_lords_win64.json`)

```json
{
  "package": "manor-lords-win64",
  "target": "Manor Lords",
  "version": "v3.1.4",
  "build_salt": "0xD2393E",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
manor-lords-win64/
├── config/
│   └── manor_lords_win64.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── manor_lords_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `manor-lords-win64-v3.1.4-x64.zip` (`v3.1.4`)
- **SHA-256 Checksum:** `a0717d7fc54ecc88d28cac318bf7af5f92dae87be41619e7fe1c41adfdb67374`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **Guided 3-Second Setup** button or the **Portable `.ZIP` Archive**, and launch `Manor Lords`.

---

## In-App Configuration View (`v3.1.4`)

![Manor Lords Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`manor lords` · `manor lords trainer` · `manor lords v3.1.4` · `manor lords windows 11` · `manor lords x64` · `manor lords download` · `manor lords github` · `manor lords 2026` · `manor lords portable` · `manor lords setup` · `manor lords config` · `manor lords release`
