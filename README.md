# Tengoto VPM Repository — MLP VRAM Optimiser

Official **VRChat Creator Companion (VCC)** package listing by **Tengoto** ([X / Twitter @Tengoto2](https://x.com/Tengoto2)).

- **Landing Page (1-Click Add to VCC):** https://tengotovpm.github.io/vpm-listing/
- **VCC Repository URL:** `https://tengotovpm.github.io/vpm-listing/index.json`

## Included Package

### MLP VRAM Optimiser (`com.tengoto.mlp-vram-optimiser` — v1.3.0)
1-Click Non-Destructive Neural Texture Compression for VRChat Avatars.

- **How it works:** Trains a small per-material **Multi-Layer Perceptron (MLP)** neural network directly on your GPU inside Unity (via ComputeShaders — zero Python, PyTorch, or cloud required) and packs up to 6 texture slots (Albedo + Alpha, Normal, AO, Metallic/Smoothness, Emission / MatCap / Alpha Masks) into **1–2 compact BC7/BC1 latent textures** plus lightweight per-material MLP weights decoded per pixel in real time.
- **100% Non-Destructive:** Generates an isolated `<Avatar> (MLP)` clone in your scene; your original avatar and materials are never modified.
- **Supported Shaders:** Poiyomi Toon/Pro (`8.1 / 9.x / 10.x`), lilToon (`1.x / 2.x`), and lilMCR (`Macaron`).
- **GPU Requirements:**
  - **Minimum:** DirectX 11 / Vulkan / Metal GPU with Compute Shader support & **4 GB VRAM** (e.g., GTX 1060 / GTX 1650 / RX 570 / Apple M1 — use `Quality: Fast` on ≤4 GB VRAM).
  - **Recommended:** Dedicated GPU with **6–8 GB+ VRAM** (e.g., RTX 2060 / RTX 3060 / RX 6600 or newer).
- **Usage:** After installing via VCC, open **`Tools -> MLP VRAM optimiser`** in Unity 2022.3.

## License
Personal, non-commercial VRChat avatar use only. See [LICENSE.txt](LICENSE.txt) for full terms (English / 日本語 / 한국어).
