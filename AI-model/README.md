# ColosseumV3 AI Model

## 1. Purpose

Develop context-aware AI characters for the Roman
Colosseum simulation in Unreal Engine.

Characters will eventually be able to:

- Recognize other actors.
- Determine conversation eligibility.
- Evaluate health, power, attack and defense.
- Estimate unknown opponent statistics.
- Remember previous encounters.
- Make combat and social decisions.

These capabilities are planned, not yet implemented.

## 2. Development Architecture

Windows:
- PyCharm interface
- Unreal Engine
- C++ and Blueprint
- Git and Git LFS
- SSH commit signing

Ubuntu WSL2:
- Python
- PyTorch
- NumPy
- GPU-accelerated computation
- Future pytest and TDD
- Future ONNX export

## 3. Verified Development Baseline

| Component | Version |
|---|---|
| Ubuntu | 24.04.5 LTS |
| WSL | 2.7.13.0 |
| Python | 3.13.14 |
| uv | 0.13.13 |
| PyTorch | 2.14.1+cu132 |
| NumPy | 2.5.5 |
| CUDA runtime | 13.2 |
| NVIDIA driver | 610.88 |
| GPU | RTX 5070 Ti Laptop GPU |
| Compute capability | 12.0 |

This is the verified reference environment, not a
minimum hardware specification.

## 4. Install WSL2

Run in Windows PowerShell:

    wsl --install -d Ubuntu-24.04

Create your Linux user account when prompted.

Verify GPU access inside Ubuntu:

    nvidia-smi

Do not install a separate NVIDIA Linux graphics driver
inside WSL2.

## 5. Install Python Development Tools

Run inside Ubuntu:

    sudo apt update
    sudo apt install -y curl ca-certificates

Install uv from its official website. Review the
installer before executing it:

    curl -LsSf https://astral.sh/uv/install.sh -o /tmp/uv-install.sh
    less /tmp/uv-install.sh
    sh /tmp/uv-install.sh

Refresh your terminal environment:

    source "$HOME/.local/bin/env"

Install the approved Python version:

    uv python install 3.13.14

Do not replace Ubuntu's system Python.

## 6. Prepare the Project

Use Windows Git to clone the ColosseumV3 repository
and switch to the AI-model branch.

From Ubuntu, navigate to the AI-model directory
inside your local repository.

For example:

    cd /mnt/c/Users/<username>/PycharmProjects/ColosseumV3/AI-model

Adjust the path to match your actual repository.

## 7. Reproduce the Python Environment

Create the environment from the committed lockfile:

    mkdir -p "$HOME/.venvs"

    UV_PROJECT_ENVIRONMENT="$HOME/.venvs/colosseumv3" \
    uv sync --locked --python 3.13.14

Activate the environment:

    source "$HOME/.venvs/colosseumv3/bin/activate"

## 8. Verify the Installation

    python --version

    python -c "import torch; print(torch.__version__)"

    python -c "import numpy; print(numpy.__version__)"

    python -c "import torch; print(torch.cuda.is_available())"

    uv pip check --python "$HOME/.venvs/colosseumv3/bin/python"

Expected GPU availability: True.

A CPU-only configuration is planned but has not yet
been implemented or verified.

## 9. Configure PyCharm

1. Open ColosseumV3.
2. Open Settings using Ctrl+Alt+S.
3. Locate Python Interpreter.
4. Add a WSL interpreter.
5. Select Ubuntu-24.04.
6. Select an existing environment.
7. Enter the following interpreter path, replacing
   the username with your Linux username:

       /home/<username>/.venvs/colosseumv3/bin/python

8. Verify Python 3.13.14.
9. Open the Python Console.
10. Import PyTorch and verify CUDA availability.

## 10. Dependency Management

- pyproject.toml: Direct project requirements.
- uv.lock: Authoritative locked dependencies.
- requirements-wsl-cuda.txt: Verified Linux package
  snapshot for inspection and reference.

Use uv sync --locked to reproduce the environment.
Do not independently upgrade packages without
reviewing and testing the resulting lockfile.

## 11. Git Workflow

Use Windows Git for:

- Staging and committing changes.
- SSH commit signing.
- Git LFS operations.
- Pulling and pushing.
- Unreal Engine asset management.

Configure the repository commit template:

    git config --local commit.template .gitmessage.txt

Run this command from the repository root.

Follow the repository AGENTS.md instructions.

Always verify the appropriate GitHub issue before
committing. Use Refs #N for partial work.

Never stage unrelated Unreal Engine assets.

## 12. Testing and Quality Assurance

The following environment checks have passed:

- CPU tensor computation.
- GPU tensor computation.
- CPU/GPU numerical consistency.
- NumPy integration.
- PyCharm WSL execution.
- Locked dependency installation.
- Separate environment reproducibility.
- Dependency synchronization.
- Regression smoke tests.

Formal pytest and TDD development will begin in
S01-02.

## 13. Troubleshooting

If Windows reports WinError 4551 when importing
PyTorch, consult ADR-001.

The tested Windows PyTorch build was blocked by
Smart App Control.

Do not disable Windows security protection simply
to install PyTorch.

If Linux Git reports unexpected Unreal asset
modifications, verify the repository using Windows
Git before staging or restoring files.

## 14. Supporting Documentation

- [Architecture decision](docs/architecture/ADR-001-WSL2.md)
- Environment test evidence (planned)
- Repository AGENTS.md
- Product backlog and sprint progress documents

## 15. Project Tracking

Branch: AI-model
Sprint: S01
User story: S01-01
GitHub issue: #2

Environment setup is verified on the original
development machine.

Cross-machine reproducibility, formal TDD and
product owner acceptance remain pending.

## 16. Official References

- https://learn.microsoft.com/windows/wsl/install
- https://learn.microsoft.com/windows/ai/directml/gpu-cuda-in-wsl
- https://docs.astral.sh/uv/
- https://pytorch.org/
- https://docs.nvidia.com/cuda/wsl-user-guide/
