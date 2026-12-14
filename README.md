# manas

Typed decision models from HITL Systems. A manas model reads a state and a set of typed
questions (`choice`, yes/no, `score`) and returns a probability for every option of every
question in one forward pass. Requests use the System One format (`POST /v1/systemone`).

Models follow the name `manas-<size>-<yymm>`.

## manas-12B-2612

A 12B model, continued from
[StrandsAgents/strands-decider-12B-gemma4-v2-2611](https://huggingface.co/StrandsAgents/strands-decider-12B-gemma4-v2-2611)
(Apache-2.0, built on `google/gemma-4-12B-it`). It was trained on public data only, with no
benchmark data. It reads text and images.

Weights: `hitl-systems/manas-12B-2612` on Hugging Face (to be published).

### Results

All results are our own runs, self-reported until each board reproduces them.

| Benchmark | manas-12B-2612 | Clef | Start model |
|---|---|---|---|
| Decision Index 0.3, public index (full suite) | **64.99** | 61.71 | 64.1 |
| Decision Index, public vision index (Winoground not included) | 61.04 | – | – |
| Typed Decisions, test accuracy (zero-shot) | **0.745** | 0.728 | – |
| Typed Decisions, calibration error (ECE) | 0.025 | 0.025 | – |
| safeagents judge bench v2, balanced accuracy | **0.868** | 0.808 | – |
| safeagents judge bench v2, category macro F1 | 0.541 | 0.563 | – |

Latency, one request at a time on one RTX PRO 6000 (Decision Index public suite): median 59 ms,
mean 151 ms.

Sources for the reference numbers: Clef's public index is its own lab run as the Decision
Index kit reproduces it; the start model's is from its model card; the Typed Decisions and
safeagents numbers are from those boards' pages.

### Use

```bash
pip install strands-decider
strands-decider serve hitl-systems/manas-12B-2612 --port 8000 --model-name manas-12B-2612
```

```bash
curl -s localhost:8000/v1/systemone -H 'content-type: application/json' -d '{
  "model": "manas-12B-2612",
  "state": "Customer: my card was charged twice for one order.",
  "questions": {"route": {"type": "choice", "instructions": "Which team handles this?",
    "criteria": {"billing": "Payments and refunds", "shipping": "Delivery", "tech": "App problems"}}}
}'
```

## Licence

The manas weights are released under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/):
attribution, non-commercial use only, share-alike. The model they continue from is Apache-2.0;
its licence and notice ship with the weights.
