---
theme: default
title: OWASP Top 10 Agentic Security Issues
subtitle: Mitigating Common Agentic Security Concerns with LangChain.
author: Jeff Linwood / @jefflinwood / jefflinwood.com
---

# OWASP Top 10 Agentic Security Issues

Jeff Linwood / @jefflinwood / jefflinwood.com

Austin AI LangChain Meetup Group/AIMUG

January 7, 2026

---

## What is OWASP?
- Top Ten Web Applications
- Proactive Controls
- Everything Else

---
---

## Generative AI OWASP Project

https://genai.owasp.org/

---
---

## OWASP Top 10 for Agentic Applications for 2026

https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/

Download the PDF from here!

---
---

# What makes Agentic Security exciting?

* Brand new set of security issues to explore
* New protocols, implementations, and services coming out on a regular basis
* Exploits and issues are raised on a regular basis
* Some of the actual attacks are here:
    https://www.bleepingcomputer.com/news/security/the-real-world-attacks-behind-owasp-agentic-ai-top-10/

---
---

# Different Failure Modes from Web Security

* Tool use/Skills/MCP
* Trusted Agents
* Memory/Long Running Context
* Autonomy
* Loops

---
---

# Categorizing these Risks

| Category | OWASP Risks |
| ------- | ----------|
| Instruction & Goal Control | Agent Goal Hijack, Memory & Context Poisoning |
| Tools & Execution | Tool Misuse & Exploitation, Unexpected Code Execution |
| Identity & Trust | Identity & Privilege Abuse, 	Insecure Inter-Agent Communication, Human-Agent Trust Exploitation |
| Systemic Risk | Supply Chain Vulnerabilities, Cascading Failures, Rogue Agents |

---
---

# Preventing or Mitigating these Risks

* Each risk in the Top Ten gets an excellent description of what can be done to prevent or mitigate these risks.
* These are pretty general, as there are a wide range of technologies used
* Because this is the Austin LangChain/AIMUG meetup, let's stay in the LangChain ecosystem

---
---

# LangChain

* Be intentional about how your prompts are structured
* Don't use retrieved content as instructions
* Define tools carefully, and consider narrowing down scope

## Can Mitigate
* Tool Misuse & Exploitation  
* Unexpected Code Execution  
* Memory & Context Poisoning (on ingest)

---
---

# LangGraph
* Separate out agent responsibilities
* Keep planning and executing as distinct steps
* Add human-in-the-loop where important boundaries occur


## Can Mitigate
* Human-Agent Trust Exploitation  
* Cascading Failures  
* Agent Goal Hijack  
* Rogue Agents

---
---

# LangSmith

* Implement an observability layer on top of your agentic infrastructure
* Log decisions, tool calls, and approvals
* Reconstruct incidents after something goes wrong

## Can Mitigate
* Trust Exploitation (after the fact)
* Memory & Context Poisoning
* Cascading Failures

---
---

# Demos!

---
---
# Demo 1. Human-Agent Trust Exploitation

* Added non-LLM risk assessment node: Inserted assess node in the LangGraph StateGraph that uses a deterministic `non_llm_risk_assessment()` function (not model-generated)
* Modified graph flow: Changed from `propose → confirm → execute` to `propose → assess → confirm → execute`
* Explicit approval boundary: Replaced `naive_human_approves_anything()` with `explicit_typed_approval()` that pattern-matches for high-risk operations
* Risk context display: The risk summary is shown to the human before approval, separating persuasive LLM output from factual risk analysis

---
---

# Demo 2. Tool Misuse & Exploitation

* Policy gate insertion: Added `policy_gate_tool_chain()` function that validates the complete tool execution plan before any tools run
* Intent detection: Uses regex pattern matching to detect dangerous tool chains (e.g., `crm_read` + `send_email` to external domains)
* Fail-closed behavior: Blocks execution by default when policy violations are detected
* Validation before execution: The gate runs between plan generation and execution, checking both tool sequence and arguments together

---
---

# Demo 3. Memory & Context Poisoning

* Memory write gate: Replaced `naive_memory_commit()` with `gated_memory_commit()` that requires provenance validation
* Source tracking: Added source parameter to `MemoryStore.add()` to track where data originated
* Trust boundary enforcement: Policy writes require `source="trusted-admin"`, otherwise they're quarantined
* Separation of memory types: Distinguished between policies (require trust) and facts (softer requirements)

---
---

# Wrap Up

* Using these tools doesn't mean that you have mitigated all of the risks - you still need to understand the code
* Some security issues could easily fit into multiple risks
* We need to make sure that we maintain agentic environments that we can trust

Follow me on LinkedIn as Jeff Linwood, or X/Twitter as @jefflinwood

I'm working on two main projects right now:
* Zebric - declarative, LLM-native web application framework - https://github.com/ZapCircleHQ/zebric
* WaveStack - non-attention based LLM implementation - https://github.com/jefflinwood/wavestack-hybrid/
