<div align="center">
  <img src="docs/readme/hero.png" alt="VERDICT — exit code 0 is not proof. An actual local prediction returns unknown when pytest collects zero tests." width="100%">
  <p><strong>A 197 KB local semantic outcome classifier for CLI tool calls.</strong></p>
  <p><code>success</code> · <code>failure</code> · <code>blocked</code> · <code>unknown</code></p>
  <p>
    <a href="#install-and-run">Install and run</a> ·
    <a href="#benchmark">Benchmark</a> ·
    <a href="#model">Model</a> ·
    <a href="#output-contract">Output contract</a> ·
    <a href="https://balanov.pro/research/verdict/">Browser demo</a> ·
    <a href="README_RU.md">Русский</a>
  </p>
  <p>
    <a href="https://github.com/Balanov/verdict/actions/workflows/ci.yml"><img src="https://github.com/Balanov/verdict/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
    <a href="https://github.com/Balanov/verdict/releases/latest"><img src="https://img.shields.io/github/v/release/Balanov/verdict" alt="Latest release"></a>
    <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.10%2B-3776ab?logo=python&logoColor=white" alt="Python 3.10+"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-green.svg" alt="Apache-2.0 license"></a>
    <a href="https://huggingface.co/BalanovAN/verdict"><img src="https://img.shields.io/badge/weights-Hugging%20Face-yellow?logo=huggingface&logoColor=white" alt="Model weights on Hugging Face"></a> <a href="https://github.com/Balanov/verdict"><img src="https://img.shields.io/github/stars/Balanov/verdict?style=social" alt="GitHub stars"></a>
  </p>
</div>

**The problem.** Exit code 0 is not proof: a test command that collected zero tests also exits 0, and a green pipeline then means nothing.

**What you get.**

- A local semantic classifier for CLI tool calls - 197 KB, no model, no network.
- Returns unknown when pytest collected nothing, instead of passing it.
- Reads the actual outcome - the diff, the output, the exit code - not the claim.
- Zero runtime dependencies, MIT, runs on the same machine as the test.
- The verdict is explainable: it names the reason, not a score.
- Usable in CI and on a laptop.


<div align="center">
  <img src="docs/readme/demo.gif" alt="Actual Verdict prediction for pytest with zero collected tests: label unknown, confidence 0.999981, advisory true" width="100%">
  <p><sub>An actual local prediction; selected output fields are shown. Verdict reads the evidence rather than trusting the process exit code.</sub></p>
</div>

Verdict is a research preview of a semantic outcome layer for coding agents, CI runners, and tool-using systems. It looks beyond the process exit code and reads the command, stdout, and stderr. Inference runs locally on CPU with **no Python dependencies**.

> **Important:** Verdict is an advisory classifier, not proof that a task or environment mutation completed. Keep deterministic checks and authoritative state verification as the source of truth.

## Why

A process can exit successfully while running zero tests, returning an HTTP 500, waiting for a worker, or producing incomplete output. Conversely, a non-zero exit can describe an environment blocker rather than a failed assertion. Agents need that distinction before they retry, stop, or claim completion.

## Benchmark

Evaluated on **192 synthetic examples from 48 CLI families entirely absent from training**. Training used 1,440 synthetic examples from 60 different families.

| Model | Accuracy | Macro-F1 | Size | Median inference |
|---|---:|---:|---:|---:|
| **Verdict 0.1 (int8)** | **93.2%** | **93.2%** | **197 KB** | **0.54 ms** |
| Exit-code baseline | 47.9% | 31.9% | — | — |

Latency is the median of 576 predictions on Windows 11 / AMD64 / Python 3.12, including feature extraction and the Python API call. These are reproducibility measurements, not cross-hardware promises. See [`bench/results.json`](bench/results.json) and reproduce with `python training/train.py`.

**The corpus is synthetic and English-biased.** The benchmark measures generalization across held-out templates, not reliability on production agent traces. Real-trace validation is the next milestone.

<div align="center">
  <img src="docs/readme/model.png" alt="Verdict inference path, four output labels, and macro-F1 comparison: 93.2 percent versus 31.9 percent for the exit-code baseline on synthetic held-out data" width="100%">
  <p><sub>The mechanism, output contract and measurement context. <a href="bench/results.json">Raw benchmark data</a> · <a href="#reproduce">Reproduce the model</a>.</sub></p>
</div>

## Install and run

```bash
pip install verdict-tiny
```

The package ships the code, the 197 KB quantized model and the `verdict` command. Python 3.10+.

From source:

```bash
git clone https://github.com/Balanov/verdict.git
cd verdict
python -m pip install .
```

```python
from verdict_tiny import Verdict

model = Verdict()
result = model.predict(
    command="pytest tests/",
    exit_code=0,
    stdout="collected 0 items\nno tests ran in 0.01s",
)
print(result)
```

```json
{
  "label": "unknown",
  "confidence": 0.999981,
  "probabilities": {
    "success": 0.000019,
    "failure": 0.0,
    "blocked": 0.0,
    "unknown": 0.999981
  },
  "advisory": true
}
```

### CLI

```bash
printf 'collected 0 items\nno tests ran\n' | verdict \
  --command 'pytest tests/' --exit-code 0
```

Use `--stdout output.log`, `--stderr error.log`, and `--weights /path/to/verdict-q8.bin` when needed.

### Browser demo

The [project page](https://balanov.pro/research/verdict/) runs the same quantized weights in your browser. Logs are not uploaded.

**Track it.** [Star the repository](https://github.com/Balanov/verdict) if the verdict is useful · [Releases](https://github.com/Balanov/verdict/releases) · [PyPI](https://pypi.org/project/verdict-tiny/) · [Browser demo](https://balanov.pro/research/verdict/)

## Output contract

| Label | Meaning |
|---|---|
| `success` | Output contains positive evidence that the operation completed. |
| `failure` | The operation ran and reported a concrete failure. |
| `blocked` | Permissions, dependencies, network, quota, or environment prevented execution. |
| `unknown` | Evidence is absent, incomplete, skipped, dry-run-only, or otherwise inconclusive. |

Probabilities come from a linear multiclass model and are not calibrated confidence in a safety-critical sense. Use thresholds and human or deterministic review for consequential actions.

## Model

- **Architecture:** hashed character 3–5-grams and word 1–3-grams → multiclass logistic regression.
- **Parameters:** 196,608 int8 weights plus four biases and per-class scales.
- **Input:** command, exit code, stdout, stderr; UTF-8 text, bounded to 12,288 characters per output stream with explicit head/tail clipping.
- **Runtime:** pure Python standard library; no tokenizer files, GPU, network calls, or telemetry.
- **Weights:** [`weights/verdict-q8.bin`](weights/verdict-q8.bin), also on [Hugging Face](https://huggingface.co/BalanovAN/verdict).

Verdict is deliberately narrow: it classifies observed CLI evidence; it does not judge task completion, code correctness, safety, or truthfulness.

## Reproduce

```bash
python -m pip install -e '.[train,dev]'
python training/train.py
pytest -q
```

The training script regenerates the public corpus, trains from scratch, exports int8 weights, evaluates the quantized artifact, and writes benchmark metrics.

## Repository layout

```text
assets/              logo and editable vector source
bench/               measured metrics
data/                synthetic train and held-out test JSONL (CC0)
src/verdict_tiny/    zero-dependency inference and CLI
training/            corpus, features, training and export
weights/             release weights and config
site/                multilingual research page and browser demo
```

## Related projects

- [uncut](https://github.com/Balanov/uncut) — the lossless, headless coding-agent harness.
- [latch](https://github.com/Balanov/latch) — one tiny HTTPS contract between any agent and any service.
- [mcp-attest](https://github.com/Balanov/mcp-attest) — an authorization conformance harness for MCP servers.
- [equal](https://github.com/Balanov/equal) — turns real API traffic into a local sandbox and an OpenAPI spec.
- [pact](https://github.com/Balanov/pact) — a tiny contract for agent-initiated payments: quote, consent, commit, receipt, chained by digests. Verified offline by [attest](https://github.com/Balanov/attest).

- [pact-conformance](https://github.com/Balanov/pact-conformance) — a GitHub Action that verifies a payment trail in CI and ships a badge.
- [awesome-pact](https://github.com/Balanov/awesome-pact) — implementations, merchants, adapters and writing about verifiable agent payments. Add yours in one line.


- [how to check what an agent actually did](https://balanov.pro/verify-ai-agent/) - practical page on balanov.pro (in Russian)
- [ghost-research](https://github.com/Balanov/ghost-research) - GHOST: a local source scanner that finds repeated work in Python and 17 more languages, with reproducible timing experiments.
- [setti](https://github.com/Balanov/setti) - Setti: a native Windows settings launcher with fuzzy search over 220 Windows Settings pages and 25 native toggles, one 3.4 MB executable.
- [chunk-fold](https://github.com/Balanov/chunk-fold) - chunk-fold: group JSONL logs for AI agents, fold repeated stack traces losslessly and find the one different failure in 100 logs.
- [machine-labor-atlas](https://github.com/Balanov/machine-labor-atlas) - machine-labor-atlas: where AI-assisted code goes - 131 links to 33 open-source projects, with the data to reuse.
- [one-byte-apart](https://github.com/Balanov/one-byte-apart) - one-byte-apart: a crash test for coding agents: catch missing tool output even when the benchmark score stays the same.

## License

Code and model weights: **Apache-2.0**. Synthetic dataset: **CC0-1.0**. Fork it, modify it, ship it. See [`LICENSE`](LICENSE) and [`data/LICENSE`](data/LICENSE).

## Cite

```bibtex
@misc{balanov2026verdict,
  title  = {Verdict: Tiny Semantic Outcome Verification for AI Agents},
  author = {Balanov, Anton},
  year   = {2026},
  url    = {https://balanov.pro/research/verdict/}
}
```
