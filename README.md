# ReShade-HDR-Installer v6.8.0 — C11 HDR & RenoDX Setup Utility

<img width="1920" height="1080" alt="images1" src="https://github.com/user-attachments/assets/a4c34f4e-5f2e-4313-939a-94d54ed9809f" />

**ReShade-HDR-Installer** (`v6.8.0`) configures ReShade 6.8 addon profiles with an HDR10 / ST 2084 PQ tone-mapping stage, optional RenoDX shaders, and color LUT chains across DirectX 11, DirectX 12, and Vulkan games.
<img width="640" height="360" alt="images2" src="https://github.com/user-attachments/assets/44783335-15c1-469d-b83f-42d6e3f1762c" />

## ST 2084 PQ Tone Mapping and Swapchain Calibration

Configured presets keep paper-white brightness, peak luminance clamping, and LUT ordering explicit so HDR displays avoid clipped highlights or crushed shadows.

- **Multi-API Coverage**: Targets DX11, DX12, and Vulkan swapchains cleanly.
- **Addon & LUT Ordering**: Loads RenoDX and custom LUT passes strictly after the base ReShade overlay stage.
- **Tested Titles**: Profiles included for GTA V, Cyberpunk 2077, Skyrim SE, and The Witcher 3.
<img width="1920" height="1080" alt="images3" src="https://github.com/user-attachments/assets/b4ec2234-491a-40c9-9755-645a0717f959" />
<img width="1920" height="1080" alt="images4" src="https://github.com/user-attachments/assets/7fab3e0f-f3ba-4057-a638-5a1fc4ed1c7d" />


## Pure C11 PQ Luminance Utility and Build Guide

The bundled C11 library (`files/src/`) computes normalized ST 2084 PQ transfer values for peak-nit targets and validates HDR profile bounds with zero external dependencies.

<img width="1920" height="1080" alt="images6" src="https://github.com/user-attachments/assets/42addafe-fea2-444b-a69c-7b232adc2638" />
<img width="1920" height="1080" alt="images5" src="https://github.com/user-attachments/assets/08b67f9a-1416-4087-8999-330bf8d4bc55" />

### Build with CMake

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
./build/reshade_hdr_calc 1000 203
```

### Troubleshooting

- **Dim or washed-out output**: Confirm HDR is active in display settings and match peak nits to your monitor EDID.
- **Black screen on startup**: Disable the optional LUT preset first, then re-enable RenoDX after verifying swapchain format.
<img width="1920" height="1080" alt="images7" src="https://github.com/user-attachments/assets/dcdab497-0774-4d4c-b08a-6064cfdcf9df" />
