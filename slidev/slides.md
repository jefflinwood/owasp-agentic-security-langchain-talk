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

* Understand how your prompts are structured
* Define tools carefully, and consider narrowing down scope

## Can Mitigate
* Tool Misuse & Exploitation  
* Unexpected Code Execution  
* Memory & Context Poisoning (on ingest)

---
---

# LangGraph
* Separate your agentic concerns
* Keep planning and executing separate
* Add human-in-the-loop


## Can Mitigate
* Human-Agent Trust Exploitation  
* Cascading Failures  
* Agent Goal Hijack  
* Rogue Agents

---
---

# LangSmith

* Implement an observability layer on top of your agentic infrastructure
* Create auditable logs for compliance purposes
* Reconstruct incidents after they occur

## Can Mitigate
* Trust Exploitation (after the fact)
* Memory & Context Poisoning
* Cascading Failures
