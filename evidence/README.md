# RescueLab — Execution Evidence

This directory contains screenshots documenting the successful integration of the LLM-based mission coordinator, reinforcement learning navigator, and n8n reporting workflow.

## 1. End-to-End Mission Execution

The final demonstration was performed using the following natural-language instruction:

**"Please rescue both people and return to base."**

The local Qwen3 1.7B model interpreted the request as a two-target rescue mission. After validation, the trained Q-learning navigator executed the mission.
<img width="1920" height="1080" alt="llm_rl_final_demonstration" src="https://github.com/user-attachments/assets/01cbf6db-c7a3-47fa-9cba-df750f8acff1" />

The execution produced the following results:

| Metric | Result |
|---|---|
| Interpreter | Qwen3 1.7B |
| Mission | Rescue A and B |
| Mission status | Completed |
| Navigation steps | 45 |
| Energy used | 49 / 80 |
| Hazard visits | 1 |
| Blocked actions | 11 |
| Total reward | 96.0 |
| n8n HTTP response | 200 |

![Final LLM and RL demonstration](llm_rl_final_demonstration.png)

*Figure 1. Successful mission execution using the local language model and trained Q-learning navigator, followed by an HTTP 200 response from n8n.*

## 2. n8n Reporting Workflow

The reporting workflow consists of three nodes:

1. **Receive mission result:** Receives the mission execution data through an HTTP webhook.
2. **Format mission report:** Processes the navigation metrics and generates a readable report.
3. **Return report:** Returns the formatted report and confirms successful processing.

All three nodes executed successfully during the final demonstration.

![Successful n8n workflow execution](n8n_successful_execution.png)

*Figure 2. Successful execution of the three-node n8n reporting workflow.*

## 3. Integration Summary

The completed system follows the architecture:

**Natural-language instruction → Qwen3 → Mission validation → Q-learning navigation → n8n reporting**

The screenshots demonstrate successful communication between the locally deployed language model, the trained reinforcement learning navigator, and the external reporting workflow.

The complete implementation, experimental results, and trained navigation model are available in the main RescueLab repository.<img width="1920" height="1080" alt="llm_rl_final_demonstration" src="https://github.com/user-attachments/assets/e1601685-093e-46b9-80f8-41357cafe4b2" />
