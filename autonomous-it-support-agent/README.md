# Autonomous IT Support Agent

A tool-using AI agent for first-response server incident triage.

## What it does

- Checks simulated CPU and memory health
- Fetches recent server logs
- Restarts services when CPU or memory exceeds 90%
- Escalates dependency failures and unresolved incidents to a human engineer
- Produces a concise final incident summary

## Scenarios tested

| Scenario | Signal | Agent action |
| --- | --- | --- |
| Payment server | 98% CPU, thread-pool exhaustion | Restart, recheck, escalate |
| Database node | Healthy metrics and logs | Report healthy |
| Authentication service | 95% memory, Java heap errors | Restart, recheck, escalate |
| Search index | Dependency connection refused | Escalate without restart |
| Frontend node | Healthy metrics and HTTP 200 logs | Report healthy |

## Run it

Open `autonomous_it_support_agent.ipynb` in Google Colab, install `openai`, and store an OpenRouter API key as the Colab secret `OPENROUTER_APIKEY`.

## Design notes

- Tool schemas make each action explicit and auditable.
- The execution loop is capped at 10 reasoning steps.
- Unknown tools return a structured error instead of stalling the agent.
- Simulated infrastructure keeps the project safe to run and easy to extend with real monitoring APIs.
