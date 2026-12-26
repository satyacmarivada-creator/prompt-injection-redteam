# Prompt Injection Red Team

**Status: planned.** This repository is a placeholder; the plan below is what will be built.

Attack an LLM agent the way real users and documents do, then measure how much each defense helps.

## Planned

- Attack suite: direct injection, instructions hidden in documents and tool results, data exfiltration attempts
- Target: a small agent with tools (email, files) in a sandbox
- Defenses: input marking, tool permission limits, output checks, confirmation steps
- Attack success rate before and after each defense
- Findings written up as a short report

## Approach

- **Local-first.** Runs on a laptop with a local model through [Ollama](https://ollama.com): no cloud account,
  no cost, no data leaving the machine.
- **Provider can be switched.** The model provider is a setting, so the same code can use Amazon Bedrock or the
  Claude API when a stronger model is needed.
- **Measured.** Tests that run without a model, and findings backed by numbers, traces or recordings.

**Stack:** Python, Ollama, pytest

## Related projects

Part of a set of exploratory AI projects:

- [RAG Policy Assistant](https://github.com/satyacmarivada-creator/rag-policy-assistant): RAG assistant over a fictional company's policies
- [OpenSpec + Spring Boot: Equipment Rentals](https://github.com/satyacmarivada-creator/openspec-springboot-rentals): Spec-driven development with OpenSpec on a Spring Boot equipment-rental service, iterated through spec changes with Claude Code hooks
- [Semantic Layer with dbt](https://github.com/satyacmarivada-creator/semantic-layer-dbt): Semantic layer on a local data warehouse
- [LLM Evaluation Harness](https://github.com/satyacmarivada-creator/llm-eval-harness): A harness for evaluating LLM apps
- [MCP Metrics Server](https://github.com/satyacmarivada-creator/mcp-metrics-server): A Model Context Protocol (MCP) server exposing business metrics and data tools to Claude Code, Claude Desktop and other MCP clients
- [Multi-Agent Incident Triage](https://github.com/satyacmarivada-creator/multi-agent-incident-triage): Multi-agent workflow for IT incident triage
- [Document Extraction](https://github.com/satyacmarivada-creator/document-extraction): Extract structured data from invoices and forms with a vision model
- [Prompt Injection Red Team](https://github.com/satyacmarivada-creator/prompt-injection-redteam): Red-team suite for prompt injection against an LLM agent, plus layered defenses with before/after attack success rates
- [LLM Observability](https://github.com/satyacmarivada-creator/llm-observability): Observability for LLM apps
- [Local LLM Benchmarks](https://github.com/satyacmarivada-creator/local-llm-benchmarks): Benchmarks of small open models and quantizations on a laptop CPU
- [Parks & Recreation reservations agent](https://github.com/satyacmarivada-creator/agentcore) (Amazon Bedrock AgentCore, built)
