# ADR-001: WSL2 AI Development Environment

## Status

Proposed for product owner acceptance.

## Context

Native Windows PyTorch execution failed with WinError 4551.
Windows Smart App Control blocked the unsigned
caffe2_nvrtc.dll library.

Disabling Windows security protection was not selected
as an acceptable development solution.

## Decision

Use Ubuntu 24.04 LTS under WSL2 for Python-based
AI development and GPU-accelerated model training.

Retain Windows for Unreal Engine development,
Git operations, Git LFS and SSH commit signing.

## Verified Environment

- WSL: 2.7.13.0
- Ubuntu: 24.04.5 LTS
- Python: 3.13.14
- uv: 0.13.13
- PyTorch: 2.14.1+cu132
- NumPy: 2.5.5
- CUDA runtime: 13.2
- GPU: NVIDIA RTX 5070 Ti Laptop GPU
- Compute capability: 12.0
- GPU architecture: sm_120

## Alternatives Considered

1. Native Windows PyTorch
   Rejected for the currently tested build because
   Windows Application Control blocks library loading.

2. Disable Smart App Control
   Rejected because it reduces Windows security.

3. CPU-only PyTorch
   Retained as a possible portable development option.
   Not yet tested.

4. WSL2 with Ubuntu
   Selected after successful CPU and GPU verification.

## Architecture

Windows:
- PyCharm user interface
- Unreal Engine
- C++ and Blueprint development
- Git and Git LFS
- SSH commit signing
- GitHub synchronization

WSL2:
- Python development
- PyTorch and NumPy
- CUDA computation
- Future pytest and TDD
- Future neural network training
- Future ONNX export

## Dependency Management

pyproject.toml declares direct dependencies.
uv.lock is the authoritative dependency lockfile.
requirements-wsl-cuda.txt records the verified
installed Linux dependency versions.

Ubuntu system Python remains unchanged.

## Git Safety

Windows Git is the authoritative Git environment.

Linux Git lacks the existing Windows Git LFS filters
and line-ending configuration. This caused unexpected
working-tree modification reports under WSL2.

Windows Git confirmed that the Unreal assets were
not reported as modified.

Do not stage Unreal assets using Linux Git until
its configuration has been independently verified.

## Verification Evidence

- PyTorch import: PASSED
- CPU computation: PASSED
- GPU computation: PASSED
- CPU/GPU numerical consistency: PASSED
- NumPy integration: PASSED
- PyCharm WSL execution: PASSED
- Lockfile validation: PASSED
- Separate environment reproduction: PASSED
- Dependency synchronization: PASSED
- Regression smoke test: PASSED

## Consequences

Advantages:
- Windows security protection remains enabled.
- GPU-accelerated AI development is available.
- Python dependencies are isolated from Windows.
- Dependency versions are reproducible.
- Existing Windows SSH keys remain in Windows.

Disadvantages:
- Two operating environments must be maintained.
- Cross-filesystem access may reduce performance.
- Developers require additional WSL2 configuration.
- Cross-machine reproducibility remains untested.
- Native Windows PyTorch remains blocked.

## Traceability

Sprint: S01
User story: S01-01
GitHub issue: #2
Commit reference: Refs #2

Product owner acceptance: Pending.
