# Contributing to ZipSR

ZipSR is a flagship open-source ecosystem under [Hesperel](https://github.com/Hesperel).

## Developer Certificate of Origin (DCO)

Every commit **must** include a `Signed-off-by:` trailer certifying the [Developer Certificate of Origin](https://developercertificate.org/):

```bash
git commit -s -m "describe your change"
```

Unsigned commits are rejected automatically in pull-request checks.

## Engineering & Benchmark Standards

1. **Multi-silicon parity:** clearly state which backend(s) (`CUDA`, `ROCm`, `Intel XPU`, `Apple MLX`, `TPU`, or CPU) were actually executed.
2. **Honest disclosures:** report memory peaks alongside driver-used totals, document regressions or failed gates, and never extrapolate microbenchmarks to end-to-end training speedups.
3. **Permissive licensing:** Apache-2.0 compatible code only; keep core dependencies minimal.
4. **No secrets or private data:** never commit credentials, tokens, local home paths, or private datasets.
