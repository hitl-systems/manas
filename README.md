# manas

**Guardrails and routing for AI tutors and agents, decided in about 60 ms.**

manas is an open-weight decision model from HITL Systems. Give it the state of a conversation
and a few typed questions (hint or answer, block or allow, which team) and it answers all of
them in one pass, with a probability for every option.

**Model:** [hitl-systems/manas-12B-2612 on Hugging Face](https://huggingface.co/hitl-systems/manas-12B-2612)

```bash
pip install strands-decider
strands-decider serve hitl-systems/manas-12B-2612 --port 8000 --model-name manas-12B-2612
```

## The current way

Most teams ask their LLM to judge every turn: seconds per check, a token bill, a verdict
without a probability, and prompt rules that miss the hundredth way of saying "just give me
the answer". In a field study of about 1,000 high-school maths students, an unguarded GPT-4
tutor led to 17% lower exam scores
([PNAS 2025](https://ideas.repec.org/a/nas/journl/v122y2025pe2422633122.html)).

## Let the LLM write. Let manas decide.

| | |
|---|---|
| **Guard every turn, not a sample.** | Every question in one ~60 ms pass. |
| **Set the line yourself.** | A calibrated probability per option: block at 0.7, review at 0.4. |
| **Your GPU, your data.** | Open weights that run in your own cloud. |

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

48 of 48 test messages were classified correctly, at 68 ms median.

## Results

| Benchmark | **manas-12B-2612** (12B) | Kev (27B) | Cloudflare Clef | Jev |
|---|---|---|---|---|
| Decision Index 0.3 (public) | **64.99** | 56.69 | 61.71 | 57.96 |
| Decision Index 0.3 vision (public) | **62.93** | – | – | – |
| Typed Decisions, accuracy | **0.745** | 0.744 | 0.728 | 0.727 |
| safeagents judge bench, balanced accuracy | 0.868 | **0.937** | 0.808 | – |

manas leads on the Decision Index at less than half Kev's size. Kev leads on safeagents.

Submitted to the
[Decision Index](https://github.com/apolinario/decision-index/pull/640) (text and vision),
[Typed Decisions](https://huggingface.co/datasets/LocalLLaMA/typed-decisions/discussions/100) and
[safeagents judge bench](https://huggingface.co/datasets/harness-hub/safeagents-judge-bench/discussions/5).

## Licence

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): free for research and
evaluation. For commercial use, open a
[discussion](https://huggingface.co/hitl-systems/manas-12B-2612/discussions).
