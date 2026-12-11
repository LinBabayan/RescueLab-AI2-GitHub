# RescueLab — Execution Evidence

This directory documents the successful integration of the LLM-based mission coordinator, reinforcement learning navigator, and n8n reporting workflow.

## 1. End-to-End Mission Execution

The final demonstration was performed using the following natural-language instruction:

**"Please rescue both people and return to base."**

The locally deployed Qwen3 1.7B model interpreted the instruction as a request to rescue targets A and B. Following mission validation, the trained Q-learning navigator executed the corresponding rescue mission.

The execution produced the following results:

| Metric | Result |
|---|---|
| Interpreter | Qwen3 1.7B |
| Mission | Rescue A and B |
| Mission status | Completed |
| Navigation steps | 45 |
| Starting energy | 80 |
| Energy used | 49 |
| Remaining energy | 31 |
| Hazard visits | 1 |
| Blocked actions | 11 |
| Total reward | 96.0 |
| n8n HTTP response | 200 |

![Final LLM and RL demonstration](llm_rl_final_demonstration.png)

*Figure 1. End-to-end mission execution demonstrating natural-language interpretation, Q-learning navigation, and successful HTTP communication with n8n.*

## 2. n8n Reporting Workflow

The reporting component was implemented using n8n Cloud. It receives the completed mission data through an HTTP webhook and generates a structured mission report.

The workflow consists of three nodes:

1. **Receive mission result:** Receives the mission execution data through an HTTP POST request.
2. **Format mission report:** Processes the navigation metrics and constructs a readable report.
3. **Return report:** Returns the formatted response to the calling application.

During the final demonstration, all three nodes executed successfully, and the workflow returned HTTP status code 200.

![Successful n8n workflow execution](n8n_successful_execution.png)

*Figure 2. Successful execution of the three-node n8n reporting workflow, with all nodes indicating successful completion.*

## 3. Integration Summary

The complete RescueLab system follows the architecture:

**Natural-language instruction → Qwen3 → Mission validation → Q-learning navigation → n8n reporting**

The language model is responsible for interpreting the requested mission, while deterministic validation checks whether the proposed objectives and constraints are supported by the environment.

Once a mission is accepted, the trained Q-learning navigator selects the movement actions required to complete the rescue objectives.

The resulting execution metrics are transmitted to n8n, which generates and returns the final mission report.

The successful demonstration confirms that these components communicate correctly and that the trained reinforcement learning policy can be integrated with a natural-language interface and an external reporting workflow.

The complete implementation, trained navigation model, experimental results, and visualizations are available in the [main RescueLab repository](https://github.com/LinBabayan/RescueLab-AI2-GitHub).
