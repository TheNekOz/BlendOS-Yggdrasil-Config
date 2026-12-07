# BlendOS Yggdrasil Config

Börked [blendOS](https://blendos.co) configuration. Toy config not in use, I went back to Nix.

## Repository layout
```
BlendOS-Yggdrasil-Config/
├── .gitattributes          # LF normalization for all text files
├── README.md
├── hosts/                  # One file per machine (deployed as /system.yaml)
│   ├── loke.yaml           # test VM (libvirt)
│   ├── odin.yaml           # self-built AMD Zen3 + NVIDIA desktop
│   └── tor.yaml            # Lenovo LOQ laptop, AMD Zen4 + NVIDIA
└── tracks/                 # Shared tracks, fetched over HTTPS by blendOS
    ├── common.yaml         # Base package set (track: custom)
    └── noctalia.yaml       # Noctalia/umbriel Wayland desktop (inherits common)
```

### Inheritance graph
```mermaid
graph TD
    common["common.yaml (track: custom)"] --> noctalia["noctalia.yaml (track: common)"]
    noctalia --> loke["loke.yaml (track: noctalia)"]
    noctalia --> odin["odin.yaml (track: noctalia)"]
    noctalia --> tor["tor.yaml (track: noctalia)"]
```

## Deploying a host
1. Copy the matching host file to `/system.yaml` on the machine:
   ```sh
   sudo cp hosts/<host>.yaml /system.yaml
   ```

2. Apply and reboot:
   ```sh
   sudo akshara update
   sudo reboot
   ```
