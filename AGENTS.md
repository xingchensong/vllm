# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **vLLM** — a high-throughput, memory-efficient inference and serving engine for Large Language Models.
It is a Python/C++/CUDA project using PyTorch, FastAPI, and gRPC. See `README.md` for project details.

### Virtual Environment

The dev environment uses a Python 3.12 venv at `/workspace/.venv`. Always activate before running commands:

```bash
source /workspace/.venv/bin/activate
```

### Building (no GPU)

Cloud VMs do not have NVIDIA GPUs. The package is installed in editable mode with `VLLM_TARGET_DEVICE=empty`,
which skips C++/CUDA extension compilation. To reinstall after dependency changes:

```bash
source /workspace/.venv/bin/activate
VLLM_TARGET_DEVICE=empty pip install -e . --no-build-isolation
```

### Lint

```bash
source /workspace/.venv/bin/activate
ruff check vllm/           # lint
ruff format --check vllm/  # format check
```

Pre-commit hooks are configured in `.pre-commit-config.yaml`. The project uses `ruff` for Python linting/formatting,
`clang-format` for C++/CUDA, and `typos` for spell checking.

### Tests

```bash
source /workspace/.venv/bin/activate
python -m pytest tests/test_logger.py tests/test_envs.py tests/test_inputs.py -v --timeout=60
```

Most tests in `tests/` require GPU hardware or model downloads. The following test files work without GPU:
`test_logger.py`, `test_envs.py`, `test_inputs.py`, `test_outputs.py`, `test_pooling_params.py`,
`test_sequence.py`, `test_logprobs.py`, `test_scalartype.py`, `test_version.py`.

Avoid `test_config.py` without network — it downloads HuggingFace model configs and may hang/timeout.

### Important caveats

- `VLLM_TARGET_DEVICE=empty` is only needed at **build/install time**; at runtime, vLLM auto-detects the platform.
  Without GPU, the platform resolves to `UnspecifiedPlatform` and the `vllm serve` CLI will fail (expected).
- The `vllm._C` native module is not available in `empty` builds — warnings about this are normal.
- The `tblib` package is required by `tests/conftest.py` but is not in `requirements/common.txt`. Install it
  separately: `pip install tblib`.
- Test dependencies are large; `requirements/test.txt` is a compiled lockfile. For basic test runs,
  install individual packages as needed rather than the full file.
