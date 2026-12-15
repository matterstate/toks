# toks

Matterstate's Rust fork of [bitemyapp/toks](https://github.com/bitemyapp/toks),
derived from [Actual Computer's toks](https://github.com/actual-computer/toks).
The default branch is `main`.

A Rust tokenizer core with NEON/AVX2 assembly, an owned Rust API, a C ABI and a
PyO3 Python package. Reviewed snapshots and pinned external oracles check token
IDs and behavior. The core remains mostly unsafe Rust; the owned API manages
model and scratch lifetimes.

## Build and test

Enter the development environment with `nix-shell`, then run:

```sh
cargo build --locked --release
python3 tools/ci/fetch_tokenizers.py
tools/ci/test.sh
make test-guard
uv build --wheel python --python 3.13
```

`make` also copies the native libraries into `build/<os>-<isa>/` for C callers.
CI runs on Linux x86-64. Linux x86-64 and macOS arm64 have been exercised;
Windows support is incomplete. See [CI](docs/ci.md) for installed-wheel checks.

To install this fork locally, run these commands from the repository root in
the Nix shell:

```sh
uv venv --python 3.13 build/python-env
uv pip install --python build/python-env/bin/python ./python
build/python-env/bin/python -c 'import toks; print(toks.__version__)'
```

This builds the checked-out fork. Installing `toks` by name from a package
registry may select the upstream package instead.

## Training batches

For large batches, you can set a fixed CPU budget instead of using the default
adaptive scheduler:

```python
import toks

tokenizer = toks.Tokenizer.from_file("tokenizer.json", threads=10, scheduling="fixed")
```

The count includes the caller. Leave CPU time for data loaders and other workers.
See the [Python](python/README.md) and [Rust](docs/api.md#batch-scheduling) APIs.

## Layout

| Path | Contents |
| --- | --- |
| `src/` | Rust library, owned API and worker pool |
| `native/` | Assembly, internal layout headers and pinned oracle data |
| `include/` | Public C ABI |
| `python/` | Python package, PyO3 crate and package tests |
| `tests/` | Rust integration tests, C ABI callers and fixtures |
| `tools/` | Validation, oracle and benchmark helpers |
| `benchmarks/` | Corpus manifest and current performance receipts |
| `docs/` | Current architecture, API, validation and performance guides |

See the [documentation index](docs/README.md), [Python API](python/README.md),
[tool guide](tools/README.md) and [contribution guide](CONTRIBUTING.md).
[Measured Qwen performance](docs/performance.md) covers decision scoring and
text preprocessing; it does not establish end-to-end inference throughput.

The code is Apache-2.0; see [LICENSE](LICENSE), [NOTICE](NOTICE),
[LICENSING.md](LICENSING.md) and [third-party notices](THIRD_PARTY_NOTICES.md).
Inherited tags preserve their original licensing; `v0.3.2` is the upstream C
release, not a release of this Rust fork. The working fork version is `0.4.0`;
see [versioning](docs/versioning.md). No `0.4.0` release tag or registry package
has been published.
