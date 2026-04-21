# sdfstudio-hardened — AI & contributor conventions

Fork of [autonomousvision/sdfstudio](https://github.com/autonomousvision/sdfstudio)
hardened for commercial use: Apache 2.0 clean stack, no GPL dependencies.

Used as library dependency by the SplatStudio product.

## Git commits

- Commits are authored solely by the human contributor.
- Do NOT add "Co-Authored-By: Claude" or similar AI attribution trailers.
- Commit messages follow conventional commits style: `chore:`, `refactor:`, `feat:`, `fix:`, `docs:`.

## License compliance (hard rules)

Code added to this repo must be under permissive licenses: Apache 2.0, MIT, BSD, ISC, zlib.

**Never add code derived from:**

- **INRIA Gaussian-Splatting License** (non-commercial): `graphdeco-inria/*`, MILo,
  SuGaR, 2DGS, GS-2M, PGSR, GOF, RaDe-GS, VCR-GauS, TrimGS, gaustudio.
- **AGPL-3 viral**: OpenSplat and any derivative fork.
- **NVIDIA Source Code License-NC** (non-commercial): NeuS2, Neuralangelo
  (the original `NVlabs/neuralangelo` repo), instant-ngp.

**Note on `nerfstudio/models/neuralangelo.py`:** the implementation retained in
this repo is a clean-room reimplementation by The Nerfstudio Team under
Apache 2.0, with commits pre-dating the NVIDIA Neuralangelo release by
~2 months. Retaining this file is safe; do NOT replace it with code from the
NVIDIA repo.

## Dependency pinning

- Only dependencies with permissive licenses (Apache 2.0, MIT, BSD, ISC, zlib).
- `pymeshlab` is forbidden (GPL-3). Use `trimesh` + `fast-simplification` instead.
- CUDA target: cu128 / PyTorch 2.7+ for Blackwell sm_120 support.

## Contribution workflow

- Work on a topic branch (e.g., `hardening-YYYY-MM-DD`), not `master`.
- Keep commits focused: one concern per commit.
- Before adding a new dependency, verify its license and confirm it is on the
  allowed list above.
