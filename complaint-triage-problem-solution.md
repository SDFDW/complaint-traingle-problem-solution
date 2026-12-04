# Complaint Triage Service

## Problem

A food delivery app gets thousands of customer complaints on a busy night (e.g. "charged twice for my biryani", "order never arrived"). An AI model reads each complaint and decides its **category, priority and support team**.

The AI worked in a demo, but it was not safe for production:

- **Wrong output:** the AI sometimes returned a team that doesn't exist, so complaints went nowhere.
- **Slow calls:** one slow AI response blocked the whole service for everyone.
- **Security gaps:** the API key was hard-coded and customer text was written to the logs.
- **No delivery process:** there was no repeatable way to build, deploy, update or roll back the service.

## Tech Stack

| Layer | Technology |
|---|---|
| API framework | FastAPI, Uvicorn |
| Validation | Pydantic v2 |
| AI call | httpx `AsyncClient` (timeout and fallback) |
| Config and secrets | pydantic-settings, `SecretStr`, Kubernetes Secret and ConfigMap |
| Logging | Structured JSON logs with `request_id` |
| Containerization | Docker (non-root user), Amazon ECR |
| Orchestration | Amazon EKS (2 replicas, health probes, rolling updates) |
| Networking and access | AWS VPC across 2 Availability Zones, load balancer, IAM role |

## Solution

I built the service around the AI call so that every complaint gets a safe answer, even when the AI is slow, down or wrong.

| Problem | Solution |
|---|---|
| AI returns invalid teams | Pydantic validates both the incoming request and the AI's answer. Invalid AI output goes to **Human Review**. |
| Slow AI blocks the service | The AI is called asynchronously with a 3-second timeout. If it is too slow, the complaint falls back to Human Review. |
| Exposed key and logs | Config comes from the environment, the key is stored as a `SecretStr` and injected through a Kubernetes Secret. Logs are JSON with a `request_id` and contain no complaint text. |
| No deployment process | The app is packaged in Docker, stored in ECR and deployed to EKS with readiness and liveness probes and zero-downtime rolling updates, so it can be rolled back safely. |

**Result:** bad input returns a clear `422` error, and any AI failure ends in Human Review instead of a crash, so no customer is left without an answer.
