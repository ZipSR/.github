<p align="center">
  <img alt="ZipSR × Hesperel" src="../assets/png/zipsr-social-og-kenosis-1280x640.png" width="760" />
</p>

<p align="center">
  <img alt="ZipSR Wordmark" src="../assets/svg/zipsr-wordmark-diamond-kenosis.svg" width="380" />
</p>

<p align="center">
  <strong>Open, multi-silicon masterless low-bit training ecosystem — an Apache-2.0 public-good organization under <a href="https://github.com/Hesperel">Hesperel</a>.</strong>
</p>

<p align="center">
  <a href="https://zipsr.org">zipsr.org</a> ·
  <a href="https://arxiv.org/abs/2612.32866">arXiv:2612.32866</a> ·
  <a href="https://github.com/Hesperel">github.com/Hesperel</a> ·
  <a href="mailto:maintainers@zipsr.org">maintainers@zipsr.org</a>
</p>

---

Removes the `4.0 B/p` FP32 master-weight copy across dense 2D weights so full-parameter training runs natively on consumer GPUs, unified-memory laptops, and diverse accelerators.

## Open-Source Repositories

| Repository | Target Silicon / Stack | Status | Reference |
| :--- | :--- | :--- | :--- |
| **`zipsr-adamw`** | PyTorch + Triton (`CUDA` · `ROCm` · `XPU`) | PyPI | `Apache-2.0` · [`arXiv:2612.32866`](https://arxiv.org/abs/2612.32866) |
| **`zipsr-mlx`** | Apple Silicon (`Metal 3.1` + C++26) | PyPI | `Apache-2.0` |
| **`zipsr-silicon`** | Near-SRAM `0-DSP` RTL hard-IP | Open-source | `Apache-2.0` |

---

<p align="center">
  <a href="../CONTRIBUTING.md">Contributing (DCO)</a> ·
  <a href="../SECURITY.md">Security</a> ·
  <a href="../CODE_OF_CONDUCT.md">Code of Conduct</a>
</p>
