# Etoro

17-year-old AI/RL builder working on adaptive AI-agent security, adversarial machine learning, and cost controls for production LLM systems.

I turn model failures into bounded experiments: learn which attacks work, measure the failure, reproduce it, and build the guardrail.

## Start here

### 1. [TriAgent](https://github.com/Perfex-3437/TriAgent)

**Adaptive prompt-injection evaluation for AI agents.** Uses strategy selection, payload mutation, synthetic-secret leakage checks, authorization scope, request budgets, and reproducible reports. The current release is an adaptive research baseline; GRPO-based policy optimization is the next research milestone.

**Proof:** local benchmark, terminal result, reproducible tests, and explicit limitations in the README.

### 2. [FRAUD-RLA](https://github.com/Perfex-3437/FRAUD-RLA)

**PPO-based adversarial evaluation of a fraud classifier.** A constrained RL agent searches an XGBoost decision boundary and records whether a bounded feature mutation changes the classifier decision.

**Proof:** reproducible training workflow, terminal-result example, attacker/defender design, and offline-only safety boundary.

### 3. [DoW API Cost Guard](https://github.com/Perfex-3437/DoW-API-Cost-Guard)

**Middleware for Denial-of-Wallet risk in LLM applications.** Estimates planned token cost, blocks requests over a per-request ceiling, and opens a session circuit breaker before runaway API spend accumulates.

**Proof:** dependency-free implementation, three passing tests, integration example, and clear production limitations.

## Research themes

- LLM security and prompt-injection testing
- Reinforcement learning for adaptive evaluation
- GRPO and reward-driven agent search
- PPO and adversarial machine learning
- AI-agent tool and trust boundaries
- Leakage, reliability, and regression evaluation
- API cost containment and safe deployment

## Writing

- [How TriAgent Leaked a Secret Code It Was Never Supposed to Find](https://perfec.hashnode.dev/how-triagent-leaked-a-secret-code-it-was-never-supposed-to-find)
- [When Your AI Agent Learns to Break Itself](https://perfec.hashnode.dev/when-your-ai-agent-learns-to-break-itself)
- [How I Built an AI Red Teaming Lab on a $0 Budget](https://perfec.hashnode.dev/how-i-built-an-ai-red-teaming-lab-on-a-0-budget-and-a-3-8gb-data-cap)
- [When Reinforcement Learning Is the Wrong Tool](https://perfec.hashnode.dev/when-reinforcement-learning-is-the-wrong-tool)

## Supporting work

[AgentHardener](https://github.com/Perfex-3437/AgentHardener) · [Attack Graph Simulator](https://github.com/Perfex-3437/Attack-Graph-Simulator) · [Auth Boundaries Detector](https://github.com/Perfex-3437/Auth-Boundaries-Inconsistency-Detector) · [Pickle Bomb Detector](https://github.com/Perfex-3437/Pickle-bomb-detector) · [Nightly Vulnerability Scanner](https://github.com/Perfex-3437/Nightly-vuln-scanner)

[All repositories](https://github.com/Perfex-3437?tab=repositories)
