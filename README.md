# Enterprise Data & Agentic Workflow Integration

AI agent-driven pipeline that ingests unstructured customer data from AWS S3, parses it using an LLM, and writes normalised records to a legacy CRM — with full API resilience and error recovery.

---

## Problem Statement

An enterprise client needs automated customer onboarding with two core constraints:
- **Legacy CRM** with an undocumented REST API prone to rate-limiting and failures
- **Unstructured S3 data** — PDFs, emails, and scanned forms with no fixed schema

---

## Repository Contents

| File | Description |
|---|---|
| `onboarding_agent.py` | Full implementation script |
| `onboarding_submission.pdf` | PDF version of the same |

---

## Architecture Overview

```
[ AWS S3 Bucket ]
       |
[ Event Trigger ] --> [ File Validator ]
       |
[ Orchestrator Agent ]
       |
[ LLM Parsing Agent ] <--> [ Context Store (Redis) ]
       |
[ Schema Mapper ] --> [ Audit Log ]
       |
[ API Gateway / Resilience Layer ]
      / \
[ CRM ] [ Dead-Letter Queue ] --> [ Alert / Retry ]
```

---

## How It Works

1. **Ingest** — S3 `ObjectCreated` event triggers the pipeline; file validator checks MIME type and size
2. **Orchestrate** — Orchestrator agent chunks large files, dispatches parse tasks, tracks state
3. **Parse** — LLM extracts structured fields (name, email, phone, plan tier, KYC status) from raw text
4. **Map** — Schema mapper translates LLM output to the legacy CRM's undocumented field names
5. **Write** — Resilient CRM client upserts the record with retry, backoff, and circuit breaker
6. **Recover** — Failed records go to an SQS DLQ for safe replay after CRM recovers

---

## Resilience Strategy

| Failure | Handling |
|---|---|
| `429 Rate Limited` | Reads `Retry-After` header, sleeps exact duration, retries |
| `5xx Server Error` | Exponential backoff with jitter (`base × 2^attempt + rand`), capped at 60s |
| `4xx Client Error` | Non-retriable — fails immediately to DLQ |
| Circuit open | 5 consecutive failures trip breaker; all calls blocked for 30s, then half-open probe |
| Bad LLM output | `json.loads` failure → straight to DLQ, no CRM call attempted |

---

## Setup

```bash
pip install boto3 openai requests python-dotenv
```

**Environment variables:**

```env
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_DEFAULT_REGION=us-east-1
OPENAI_API_KEY=...
CRM_API_KEY=...
CRM_BASE_URL=https://crm.internal/api/v1
DLQ_URL=https://sqs.us-east-1.amazonaws.com/123/onboarding-dlq
```

**Run:**

```bash
python onboarding_agent.py
```

---

## Key Design Decisions

- **LLM temperature = 0.0** for deterministic, structured extraction
- **Audit log fires before the CRM call** — safe crash recovery and idempotent replay
- **DLQ carries the full S3 key** — replay never re-runs ingestion or LLM parsing
- **Circuit breaker is independent of retry loop** — they compose without interfering
- **Swap LLM provider** by replacing `OpenAI()` with `anthropic.Anthropic()`
