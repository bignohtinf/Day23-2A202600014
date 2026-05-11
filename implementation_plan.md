# Implementation Plan - Day 23 Observability Lab

This plan outlines the steps to complete the Day 23 Observability Lab with full core points (100) and both bonuses (+20).

## 0. Environment Setup
- [ ] Initialize `.env` from `.env.example`.
- [ ] **Action Required**: Create a free Slack workspace and get an [Incoming Webhook URL](https://api.slack.com/messaging/webhooks).
- [ ] Update `SLACK_WEBHOOK_URL` in `.env`.
- [ ] Run `make setup` to pull images and verify Docker/RAM.
- [ ] Run `make up` to start the 7-service stack.

## 1. Instrument FastAPI (Track 01)
- [ ] Implement Prometheus metrics in `01-instrument-fastapi/app.py`:
    - `inference_requests_total` (Counter)
    - `inference_latency_seconds_bucket` (Histogram)
    - `inference_active_gauge` (Gauge)
    - `inference_quality_score` (Summary/Gauge)
    - `inference_tokens_total` (Counter)
- [ ] Add OpenTelemetry instrumentation for traces.
- [ ] Configure structured JSON logging with `trace_id`.

## 2. Dashboard & Alerts (Track 02)
- [ ] Verify 3 dashboards are loaded in Grafana (Overview, SLO Burn-Rate, Cost & Tokens).
- [ ] Trigger alerts using `make alert` and verify Slack notifications.
- [ ] Capture screenshots of dashboards and Slack messages.

## 3. Tracing & Logs (Track 03)
- [ ] Configure OTel Collector for tail-sampling (retain errors, 1% healthy).
- [ ] Verify traces in Jaeger UI.
- [ ] Verify structured logs in Loki/Grafana Explore.

## 4. Drift Detection (Track 04)
- [ ] Run `make drift` to execute PSI/KL/KS analysis.
- [ ] Review `drift-summary.json` and Evidently HTML report.
- [ ] Update `REFLECTION.md` with drift explanations.

## 5. Integration & Reflection (Track 05)
- [ ] Connect stub metrics from previous days (16-22).
- [ ] Complete all sections in `submission/REFLECTION.md`.

## 6. Bonuses
- [ ] **Bonus B1 (Pyroscope)**: Requires WSL2. Run the Pyroscope stack and capture the flame graph for the app.
- [ ] **Bonus B2 (Langfuse)**: Self-host Langfuse and capture a LangChain trace.

---

### Getting Started

1. I will start by setting up your `.env` file.
2. I will then guide you through the instrumentation of the FastAPI app.
3. For the **eBPF Bonus**, I recommend running the lab commands inside your **WSL2 (Ubuntu)** terminal as it is required for Pyroscope.
