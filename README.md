# decoupled-wbc-groot

Packaging-friendly extraction of the `decoupled_wbc` **G1 Gear-WBC policy
runtime** from NVIDIA's
[GR00T-WholeBodyControl](https://github.com/NVlabs/GR00T-WholeBodyControl),
kept byte-identical to a pinned upstream commit so it can be installed with
plain `pip` for reproducibility — no git-lfs, no parent-directory references,
no teleop/ROS dependency tree.

```bash
pip install "decoupled_wbc @ git+https://github.com/Nagi-ovo/decoupled-wbc-groot.git"
```

## Provenance

- Upstream: `https://github.com/NVlabs/GR00T-WholeBodyControl`
- Commit: `021df739f0b36e514399f0030e3a195683a46383`
- Every extracted file is **byte-identical** to that commit; see
  `PROVENANCE.sha256` (paths relative to upstream `decoupled_wbc/`). Verify
  against an upstream checkout with:

  ```bash
  cd <GR00T-WholeBodyControl>/decoupled_wbc && sha256sum -c <here>/PROVENANCE.sha256
  ```

- Only `pyproject.toml`, this README, and `LICENSE` (copied from the upstream
  repo root) are new. The declared dependencies are reduced to what the
  extracted modules actually import (numpy, torch, onnxruntime, pyyaml);
  upstream's scipy pin and `[full]` teleop stack are not needed by this
  closure.

## What is included

The import closure of `decoupled_wbc.control.policy.g1_gear_wbc_policy`
(`G1GearWbcPolicy` — the Balance/Walk lower-body WBC runtime) plus its config:

```
decoupled_wbc/
  __init__.py  version.py
  control/base/policy.py            # Policy ABC
  control/policy/g1_gear_wbc_policy.py
  control/utils/gear_wbc_utils.py
  sim2mujoco/resources/robots/g1/g1_gear_wbc.yaml
```

**Not included:** the ONNX policy weights (dual-licensed upstream artifacts —
download them from the upstream repo and pass `model_path` explicitly),
simulators, teleop, ROS, deployment tooling.

## Why an extraction instead of a git dependency on upstream

The upstream repo cannot be installed as a pinned git dependency in practice:
cloning requires git-lfs smudge for large model/mesh blobs, and
`decoupled_wbc/pyproject.toml` references `../README.md` / `../LICENSE`
outside the package subdirectory, which modern build isolation (uv) rejects.

## License

Source code: Apache License 2.0 (see `LICENSE`, copied from upstream; the
upstream repo is dual-licensed, but the non-Apache terms apply to model
weights and assets, which this extraction does not contain).
