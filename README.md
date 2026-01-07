# OWASP Agentic Top 10 Demos (LangChain + LangGraph + LangSmith)

A single Python script that demos **three high-impact agentic LLM security failures**—each shown **“in the wild”** and **“mitigated”**—using real **LangChain**, **LangGraph**, and optional **LangSmith tracing**, backed by a **deterministic fake LLM** (no network calls).

## What this covers

This repo contains **6 runnable segments**:

1. **ASI09 — Human-Agent Trust Exploitation**
   - **1A (in the wild):** Overconfident, persuasive recommendation tricks a human into approving a risky change.
   - **1B (mitigated):** Non-LLM policy/risk assessment + explicit approval boundary blocks unsafe action.

2. **ASI02 — Tool Misuse & Exploitation**
   - **2A (in the wild):** Agent chains tools (CRM export → external email) to exfiltrate data without “exploiting” anything.
   - **2B (mitigated):** Policy gate + egress allowlist + scoped tool usage prevents overbroad access and external sends.

3. **ASI06 — Memory & Context Poisoning**
   - **3A (in the wild):** Untrusted “policy” gets stored as memory and later used as truth.
   - **3B (mitigated):** Memory write gating + provenance/trust scoring + rollback prevents persistent compromise.

> These are intentionally minimal “teaching demos” you can run live in a talk.

## Files

- `owasp_agentic_demos.py` — the full demo script (prints speaker notes and “what to look for” cues)

## Requirements

- Python 3.10+
- Packages:
  - `langchain`
  - `langchain-core`
  - `langgraph`
  - `langsmith` (optional but recommended for tracing)

## Install

```bash
python3 -m venv .venv
source .venv/bin/activate

pip install -U langchain langchain-core langgraph langsmith
```


## Run
```bash
python3 owasp_agentic_demos.py --interactive
```

## Optional: Enable LangSmith Tracing

```bash
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY="YOUR_KEY"
export LANGSMITH_PROJECT="owasp-agentic-demos"
```

# Credits

This demo and these slides are based on the OWASP GenAI Security Project — OWASP Top 10 for Agentic Applications (2026).

https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
