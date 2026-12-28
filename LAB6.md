//cat > LAB6.md <<'EOF'
# AI381 Lab 6 — Serve an LLM, Build an Agent, Trace, Evaluate, Price It

**Course:** AI381 Machine Learning Operations  
**Instructor:** Dr. Tariq Al-Omari  
**University:** Jordan University of Science and Technology (JUST)  
**Semester:** Fall 2026/27

## 1. Overview

Lab 6 extends the previous MLOps work by serving a Large Language Model (LLM), building a Retrieval-Augmented Generation (RAG) agent, connecting the agent to the existing churn prediction API, tracing agent execution, evaluating responses, applying guardrails, and monitoring LLM performance and cost.

## 2. Model Serving

- Model: `qwen2.5:3b`
- Runtime: Ollama
- Execution: Local CPU deployment (Option B)
- Container image: `ghcr.io/ehdaa-rami/ai381-lab6-llm:e78a476`
- Local LLM endpoint: `http://localhost:8003`
- OpenAI-compatible gateway: `http://localhost:8001`

The local container is limited to 2 CPUs and 4 GB of memory.

## 3. RAG Agent

The agent retrieves relevant information from the documentation in `llm/docs/` and uses the retrieved context to answer user questions.

The agent also connects to the existing churn prediction API as a tool, allowing it to request churn predictions when the required customer information is provided.

## 4. Tracing

MLflow is used to record agent execution traces.

The traces include agent execution, document retrieval, and LLM calls, making it possible to inspect the execution flow and token usage.

MLflow tracking UI: `http://localhost:5000`

## 5. Evaluation and Guardrails

The evaluation dataset contains 20 golden questions in English and Arabic, covering RAG responses, tool usage, and refusal behavior.

Local evaluation using exact-match scoring achieved:
- Overall exact match: 100% (20/20)
- English exact match: 100%
- Arabic exact match: 100%

The evaluation was run with `--no-judge`, so no LLM-as-a-judge score was calculated.

The agent also includes prompt-injection guardrails and automated tests.

## 6. Monitoring

Prometheus collects metrics from the LLM gateway, including:
- Request counts
- Prompt token counts
- Generation token counts
- Request latency
- Time to First Token (TTFT)

Grafana dashboard: `Lab 6 - LLM Monitoring`

Grafana UI: `http://localhost:3000`

## 7. CI/CD

GitHub Actions workflows are used for CI, building and publishing the LLM image to GitHub Container Registry (GHCR), and running the evaluation gate.

The local deployment option was selected instead of Azure Container Apps.

## 8. Benchmarking and Cost

The LLM benchmark was run with 8 requests and a cost assumption of `$0.216` per hour.

Detailed cost assumptions and benchmark results are documented in `COST.md`.

## 9. Tests

The agent test suite was executed with:

`python -m pytest llm/tests -q`

Result: **21 tests passed**.

The full local evaluation was executed with:

`MLFLOW_TRACKING_URI=http://localhost:5000 python -m llm.eval.run_eval --no-judge --threshold 0.7`

Result: **20/20 questions passed**.
