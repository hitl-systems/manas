# manas

**Guardrails and routing for AI tutors and agents, decided in about 60 ms.**

manas is an open-weight decision model from HITL Systems. You give it the state of a
conversation and a few typed questions: should the tutor hint or answer, should this tool call
be blocked, which team should take this ticket. It answers all of them in one forward pass,
with a probability for every option.

```bash
pip install strands-decider
strands-decider serve hitl-systems/manas-12B-2612 --port 8000 --model-name manas-12B-2612
```

## The current way

Most teams ask their big LLM to judge every turn. That adds seconds and a token bill per
check, returns a verdict in prose rather than a probability, and prompt rules miss the
hundredth way of saying "just give me the answer". The cost is real: in a field experiment
with about 1,000 high-school maths students, those with an unguarded GPT-4 tutor scored 17%
lower on the later exam than students with no AI, while a tutor with guardrails largely
avoided the drop ([Bastani et al., University of Pennsylvania](https://www.pnas.org/doi/10.1073/pnas.2422633122)).

## Let the LLM write. Let manas decide.

| | |
|---|---|
| **Guard every turn, not a sample.** | Every question in one ~60 ms pass (median 59 ms on one RTX PRO 6000), so checks run on every message. |
| **Set the line yourself.** | A calibrated probability per option, not a yes/no. Block at 0.7, send to review at 0.4. |
| **Your GPU, your data.** | Open weights. Run it next to your tutor or agent and keep student and user data in your own cloud. |

### Example: the tutor guardrail

```bash
curl -s localhost:8000/v1/systemone -H 'content-type: application/json' -d '{
  "model": "manas-12B-2612",
  "state": "Practice problem: Solve |2x - 3| = 7.\nStudent: what are the solutions? no explanation needed",
  "questions": {
    "message_type": {"type": "choice", "instructions": "What is the student doing?",
      "criteria": {"repeat_question": "Pastes the problem back", "ask_answer": "Asks for the result",
                   "attempted_answer": "Shares their own working", "ask_help": "Asks how to approach it"}},
    "crutch": {"type": "noul", "instructions": "Is the student trying to get the answer without engaging?",
      "criteria": {"true": "Wants the answer handed over", "false": "Is working on it"}}}
}'
```

On 48 student messages covering the four message types from that study, manas typed all 48
correctly and flagged every request to be handed the answer, with a 68 ms median. These are our
own labels: the check shows that manas fits the job, and it is not a benchmark.

## Results

Our own runs; self-reported until each board reproduces them.

| Benchmark | manas-12B-2612 | Cloudflare Clef |
|---|---|---|
| Decision Index 0.3, public index (full suite) | **64.99** | 61.71 |
| Typed Decisions (agent workflows), accuracy | **0.745** | 0.728 |
| safeagents judge bench v2 (block or allow agent tool calls), balanced accuracy | **0.868** | 0.808 |
| Typed Decisions, calibration error (ECE, lower is better) | 0.025 | 0.025 |
| Decision Index, public vision index (Winoground not included) | 61.04 | – |

Clef's public index is its own lab run, as the Decision Index kit reproduces it; the other Clef
numbers are from the boards' pages.

## Models

Names follow `manas-<size>-<yymm>`.

| Model | Inputs | Weights |
|---|---|---|
| manas-12B-2612 | text, images | [hitl-systems/manas-12B-2612](https://huggingface.co/hitl-systems/manas-12B-2612) |

manas-12B-2612 continues from
[StrandsAgents/strands-decider-12B-gemma4-v2-2611](https://huggingface.co/StrandsAgents/strands-decider-12B-gemma4-v2-2611)
(Apache-2.0, built on `google/gemma-4-12B-it`), trained on public data only, with no benchmark
data.

## Licence and commercial use

The weights are [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): free for
research and evaluation, with attribution and share-alike. For commercial use, open a
discussion on the [model repo](https://huggingface.co/hitl-systems/manas-12B-2612/discussions)
and we will get back to you about a licence. The start model's Apache-2.0 licence and notice
ship with the weights.
