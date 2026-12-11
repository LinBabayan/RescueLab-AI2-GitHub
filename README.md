# RescueLab — reinforcement learning and LLM-based rescue planning

AI2 course project. RescueLab connects a tabular reinforcement learning navigator to a natural-language mission coordinator and an n8n reporting workflow. The simulator uses a fixed maze with two rescue targets, walls, hazards and a limited energy budget.

## Project structure

- `notebooks/RescueLab_Part1_Complete_Colab.ipynb` — maze environment, Monte Carlo control, SARSA, Q-learning, epsilon-greedy and softmax, energy-state experiment, evaluation, policy/value plots and pixel-art replay
- `notebooks/RescueLab_Part2_Live_Demo_Colab.ipynb` — mission parsing, validation, navigator execution, comparisons and reporting
- `models/rescue_navigator.json` — trained mission-conditioned Q-table for A, B and A+B
- `automation/RescueLab_n8n_Report_Workflow.json` — webhook → format report → webhook response
- `results/part1/` and `results/part2/` — measured outputs, learning visualizations and evaluation tables

## Architecture

`user instruction → Qwen3 1.7B (Ollama) → deterministic validation → saved Q-learning navigator → n8n → report`

The LLM extracts the mission and constraints; it does not select movement actions. The navigator operates on the fixed map and uses a starting energy of 80. Hazard tiles are penalized but traversable. The n8n workflow formats measured results; it does not execute the navigator.

## Part 1 — navigation results

| Mission | Success | Steps | Reference | Hazard visits |
|---|---|---:|---:|---:|
| Rescue A | True | 28 | 24 | 0 |
| Rescue B | True | 32 | 28 | 0 |
| Rescue A and B | True | 45 | 32 | 1 |

These values come from `results/part1/mission_conditioned_results.csv`. The reference route is a separate known-map planner, not an RL training signal.

### Learned navigation

![Pixel-art rescue mission](results/part1/q_learning_mission_3.gif)

### Learned policy and state values

![Policy arrows and state values](results/part1/policy_value_m3_r0_e60.png)

The five-seed comparison is preserved in [`previous_five_seed_summary.csv`](results/part1/previous_five_seed_summary.csv), from an earlier executed experiment using the same settings.

## Part 2 — language interpretation evaluation

| Interpreter | Test cases | Accuracy | Accepted missions |
|---|---:|---:|---:|
| Rule-based baseline | 12 | 100% | 6 |
| Qwen3 1.7B | 12 | 75% | 7 |

See [`parser_evaluation.csv`](results/part2/parser_evaluation.csv) for individual instructions, rejections and timings. This small fixed test set is not evidence of general language understanding. The notebook may also contain earlier baseline and OpenAI API cells; the final live demonstration uses a **local Qwen3 1.7B model through Ollama**, with a later notebook cell overriding the OpenAI parser.

### Mission routes

![Rescue routes](results/part2/mission_routes.png)

## Running locally

Requires Python 3.12, VS Code/Jupyter or JupyterLab, and Ollama for the LLM part.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
ollama pull qwen3:1.7b
```

Open the Part 1 notebook to reproduce RL training or the Part 2 notebook to use its embedded saved navigator. For Part 2, run the setup and coordinator cells in order and use the **Qwen3 local integration cell** before the interpreter evaluation or final demonstration. The original OpenAI section must remain disabled when using Ollama. No OpenAI API key is needed for the local implementation.

To demonstrate reporting, import the workflow JSON into n8n, start its test webhook, and set the webhook URL in the Part 2 demonstration cell. Test webhooks are temporary and are deliberately not stored in this public repository.

## Limitations

This is a deterministic educational simulation, not a physical rescue system. It supports only targets A and B and the fixed energy budget. The LLM may misinterpret unusual instructions, which is why mission validation is separate from language parsing. Reported results apply to this map and evaluation configuration.
