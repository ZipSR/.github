<p align="center">
  <img alt="ZipSR × Hesperel" src="../assets/png/zipsr-social-og-kenosis-1280x640.png" width="760" />
</p>

<p align="center">
  <img alt="ZipSR Wordmark" src="../assets/svg/zipsr-wordmark-diamond-kenosis.svg" width="380" />
</p>

<p align="center">
  <strong>Open, multi-silicon masterless low-bit training ecosystem — an open-source public-good technical organization maintained under <a href="https://github.com/Hesperel">Hesperel</a> (Apache-2.0).</strong>
</p>

<p align="center">
  <em>从属于 <a href="https://github.com/Hesperel">Hesperel</a> 的开源公益技术维护组织（Apache-2.0 Public Good）：跨五硅的无主低比特训练生态。</em>
</p>

<p align="center">
  <a href="https://zipsr.org">zipsr.org</a> ·
  <a href="https://zipsr.com">zipsr.com</a> ·
  <a href="https://arxiv.org/abs/2612.32866">arXiv:2612.32866</a> ·
  <a href="https://github.com/Hesperel">github.com/Hesperel</a>
</p>

---

## Governance & Mission

**ZipSR** is formally organized under the **[Hesperel](https://github.com/Hesperel)** umbrella as an **Apache-2.0 Public Good** technical maintenance organization. It removes the `4.0 B/p` FP32 master-weight copy across dense 2D weights so full-parameter LLM, MoE, diffusion, and RL training can run natively across consumer GPUs, unified-memory laptops, and diverse datacenter accelerators.

- **Research & Specs:** [`zipsr.org`](https://zipsr.org)
- **Engineering, Releases & Cloud Templates:** [`zipsr.com`](https://zipsr.com)
- **Parent Organization:** [`github.com/Hesperel`](https://github.com/Hesperel) (`hesperel.org` · `hesperel.com`)

## Five-Silicon Repository Roadmap

| Repository | Target Silicon / Stack | Status | License / Reference |
| :--- | :--- | :--- | :--- |
| **`zipsr-adamw`** | PyTorch + Triton (`NVIDIA CUDA` · `AMD ROCm` · `Intel XPU`) | Published on PyPI | Apache-2.0 · [`arXiv:2612.32866`](https://arxiv.org/abs/2612.32866) |
| **`zipsr-mlx`** | Apple Silicon (`Metal 3.1` + C++26 zero-CoW) | Published on PyPI | Apache-2.0 · companion package |
| **`zipsr-silicon`** | Near-SRAM `0-DSP` RTL hard-IP | Open-source RTL | Apache-2.0 · companion package |
| **`zipsr-jax`** *(reserved)* | Google TPU (`JAX` / `Pallas`) | Planned / reserved | Apache-2.0 |
| **Cloud 1-Click Templates** *(reserved)* | Reproducible multi-vendor GPU/XPU quickstart recipes | Planned / reserved | Apache-2.0 |

## Brand Assets (`7` SVG + `7` PNG)

| Slot | Path |
| :--- | :--- |
| Primary Org Avatar (`Kenosis`) | `assets/png/zipsr-avatar-kenosis-1024.png` (also `-512.png`) |
| Alternate Avatars | `assets/png/zipsr-avatar-{5silicon-1024,mono-dark-1024,washi-light-1024}.png` |
| Social / OpenGraph Banners | `assets/png/zipsr-social-og-{kenosis,5silicon}-1280x640.png` |
| Vector Marks | `assets/svg/zipsr-mark-{5silicon,diamond-faceted,kenosis,mono}.svg` |
| Vector Wordmarks | `assets/svg/zipsr-wordmark-{arch,diamond-kenosis,modular-5silicon}.svg` |

## Contributing & Security

- All commits require DCO sign-off (`git commit -s` / `Signed-off-by:`). See [`CONTRIBUTING.md`](../CONTRIBUTING.md).
- Report security issues privately via GitHub Private Vulnerability Reporting. See [`SECURITY.md`](../SECURITY.md).
- Community expectations are documented in [`CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md).
