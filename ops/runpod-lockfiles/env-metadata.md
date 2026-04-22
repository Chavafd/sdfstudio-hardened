# RunPod H100 SXM env lockfile

Generated: 2026-04-22T21:29:52+00:00
GPU: NVIDIA H100 80GB HBM3
GPU capability: (9, 0)  # sm_90 Hopper
CUDA driver: 580.126.09
CUDA toolkit (conda env, for cuda-toolkit package): 12.1
CUDA toolkit (system, used as CUDA_HOME for tinycudann build): 12.4
Python: 3.11.15
Torch: 2.7.0+cu128
Torch CUDA runtime: 12.8
tinycudann: 2.0 (editable git HEAD)
TORCH_CUDA_ARCH_LIST: "9.0"
CC: /usr/bin/gcc (11.4.0, Ubuntu 22.04 system gcc — set via $CC; note that `which gcc` after activating the env resolves to the conda-forge gcc because of PATH, but CUDA/CXX extensions read $CC/$CXX directly)
CXX: /usr/bin/g++

## Path layout (from Plan split strategy)

- conda binary:             /root/miniconda3/              (overlay, ephemeral)
- sdf env:                  /root/miniconda3/envs/sdf/     (overlay, ephemeral)
- fork code (this repo):    /workspace/sdfstudio-hardened/ (network mfs, persistent)
- datasets:                 /workspace/datasets/           (network mfs, persistent)
- training outputs:         /workspace/outputs/            (network mfs, persistent)
- caches:                   /workspace/.cache/{pip,torch,huggingface} (network, persistent+reusable)

## Key deviations from runbook

1. `/workspace` is RunPod's mfs network filesystem (not local volume). Conda installs to
   network FS are ~50× slower than overlay. Keep env on overlay, data on network.
2. Runbook specified torch 2.7.0 + cu121, but torch cu121 index maxes at 2.5.1.
   Installed torch==2.7.0+cu128 (matches fork pyproject.toml `torch>=2.7,<3` and
   commit c1a9ace "torch 2.7+ cu128").
3. tinycudann 1.7+ refused to build against setuptools >=81 (removed `pkg_resources`).
   Pinned `setuptools<80` inside the env.
4. `CUDA_HOME` set to `/usr/local/cuda` (system nvcc 12.4) rather than the conda env's
   12.1 — 12.4 is a closer match to torch's 12.8 build.

## To reproduce in a new H100 pod

1. Install miniconda to `/root/miniconda3` (overlay, fast).
2. `conda env create -f ops/runpod-lockfiles/conda-env-h100-sm90.yml`
3. `conda activate sdf && export CUDA_HOME=/usr/local/cuda TORCH_CUDA_ARCH_LIST=9.0`
4. `pip install --no-build-isolation "setuptools<80" ninja`
5. `pip install --no-build-isolation torch==2.7.0 torchvision --index-url https://download.pytorch.org/whl/cu128`
6. `pip install --no-build-isolation git+https://github.com/NVlabs/tiny-cuda-nn/#subdirectory=bindings/torch`
7. `cd /workspace/sdfstudio-hardened && pip install --no-build-isolation -e .`
8. `pip install -r ops/runpod-lockfiles/pip-freeze-h100-sm90.txt --no-deps` (optional — pins exact versions on top of the above)
9. Smoke test: `python -c "import torch, tinycudann, nerfstudio; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"`

