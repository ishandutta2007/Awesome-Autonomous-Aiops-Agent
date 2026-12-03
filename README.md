# Awesome-Autonomous-Aiops-Agent

# Awesome Autonomous AIOps Agent [![Awesome](https://awesome.re)](https://awesome.re)

Top Autonomous Aiops Agent (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source autonomous AIOps agents, AI SRE & incident investigation agents (Resolve / Traversal / Datadog AI Agent alternatives), Kubernetes & cloud diagnostic AI copilots (K8sGPT / kubectl-ai / HolmesGPT), event-driven auto-remediation & runbook automation engines (Shoreline / StackStorm / Robusta), alert correlation platforms (Keep), agent evaluation benchmarks (AIOpsLab), and commercial SaaS autonomous AIOps platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Autonomous AI SRE, Incident Investigation & Root-Cause Analysis (RCA) Agents](#autonomous-ai-sre-incident-investigation--root-cause-analysis-rca-agents)
  - [Kubernetes & Cloud-Native AI Troubleshooting Agents](#kubernetes--cloud-native-ai-troubleshooting-agents)
  - [Event-Driven Auto-Remediation & Runbook Automation Engines (Shoreline Alternatives)](#event-driven-auto-remediation--runbook-automation-engines-shoreline-alternatives)
  - [AIOps Alert Correlation, Deduplication & Incident Management (BigPanda / Moogsoft Alternatives)](#aiops-alert-correlation-deduplication--incident-management-bigpanda--moogsoft-alternatives)
  - [Autonomous AIOps Benchmarks, Datasets & Agent Evaluation Harnesses](#autonomous-aiops-benchmarks-datasets--agent-evaluation-harnesses)
  - [Observability MCP Servers & Agent Telemetry Toolkits](#observability-mcp-servers--agent-telemetry-toolkits)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Autonomous AI SRE, Incident Investigation & Root-Cause Analysis (RCA) Agents

* [HolmesGPT (Robusta)](https://holmesgpt.dev) - Leading open-source AI agent for alert investigation and root-cause analysis that connects to Prometheus, Kubernetes, Loki, Tempo, Jira, and GitHub to diagnose incidents automatically. ([Source Code](https://github.com))
* [IncidentFox](https://github.com) - Open-source AI SRE agent engineered to triage production alerts, correlate metrics/logs/deployments, pinpoint root causes, and draft postmortems.
* [OpsMate](https://github.com) - Open-source SRE AI assistant and workflow engine empowering engineers to troubleshoot infrastructure, execute diagnostics, and automate runbooks via natural language.
* [RCAgent](https://github.com) - Open-source tool-augmented LLM autonomous agent framework from Alibaba built for cloud root-cause analysis and log diagnostics.
* [SWE-agent](https://swe-agent.com) - Autonomous open-source software engineering agent from Princeton NLP frequently paired with observability pipelines to synthesize hotfix pull requests from production stack traces. ([Source Code](https://github.com))

### Kubernetes & Cloud-Native AI Troubleshooting Agents

* [K8sGPT](https://k8sgpt.ai) - CNCF open-source tool for scanning Kubernetes clusters, diagnosing pod/node/network issues, and explaining root causes in plain English using local Ollama or cloud LLMs. ([Source Code](https://github.com))
* [kubectl-ai (Google Cloud Platform)](https://github.com) - Open-source AI-powered Kubernetes assistant translating natural-language troubleshooting intent into `kubectl` diagnostics and manifest fixes.
* [Botkube](https://botkube.io) - Open-source collaborative troubleshooting and monitoring assistant for Kubernetes integrated with Slack, Microsoft Teams, Discord, and AI diagnostics. ([Source Code](https://github.com))
* [Kopylot](https://github.com) - Open-source AI assistant for Kubernetes built to audit deployments, diagnose failing workloads, and explain cluster health.

### Event-Driven Auto-Remediation & Runbook Automation Engines (Shoreline Alternatives)

* [Robusta](https://robusta.dev) - Open-source Kubernetes troubleshooting and automation platform that enriches Prometheus alerts with pod logs, events, and automated remediation playbooks. ([Source Code](https://github.com))
* [StackStorm](https://stackstorm.com) - Event-driven open-source automation platform ("IFTTT for Ops") used to wire monitoring alerts to automated diagnostic and self-healing remediation workflows. ([Source Code](https://github.com))
* [Rundeck (Community Edition)](https://rundeck.com) - Open-source runbook automation and self-service operations console enabling safe incident diagnostics and remediation execution. ([Source Code](https://github.com))
* [n8n](https://n8n.io) - Fair-code / open-source workflow automation platform with native AI Agent nodes for orchestrating webhook-driven alert triage and ChatOps remediation. ([Source Code](https://github.com))

### AIOps Alert Correlation, Deduplication & Incident Management (BigPanda / Moogsoft Alternatives)

* [Keep](https://keephq.dev) - Open-source AIOps and alert management platform featuring AI-driven alert correlation, deduplication, topology mapping, and automated incident workflows. ([Source Code](https://github.com))
* [Dispatch (Netflix)](https://github.com) - Open-source crisis and incident management orchestration framework integrating Slack, Jira, Google Docs, and Zoom for automated incident response.
* [OneUptime](https://oneuptime.com) - Complete open-source observability and incident management platform combining status pages, on-call rotation, alerting, logs, traces, and postmortems. ([Source Code](https://github.com))
* [Grafana OnCall (OSS)](https://grafana.com) - Developer-friendly open-source incident response and on-call management tool with alert grouping, escalation chains, and ChatOps. ([Source Code](https://github.com))

### Autonomous AIOps Benchmarks, Datasets & Agent Evaluation Harnesses

* [AIOpsLab (Microsoft)](https://github.com) - Open-source framework and live microservice fault-injection benchmark suite by Microsoft for building, testing, and evaluating autonomous AIOps agents.
* [ITBench (IBM Research)](https://github.com) - Open-source benchmark suite evaluating autonomous AI agents across real-world SRE incident diagnosis, FinOps, and compliance remediation scenarios.

### Observability MCP Servers & Agent Telemetry Toolkits

* [Grafana MCP Server (`mcp-grafana`)](https://github.com) - Official open-source Model Context Protocol (MCP) server allowing AI agents to query Prometheus metrics, Loki logs, Tempo traces, and Grafana dashboards directly.
* [Prometheus MCP Server](https://github.com) - Open-source MCP server exposing PromQL querying, metric discovery, and alert inspection tools to autonomous SRE agents.
* [Kubernetes MCP Server](https://github.com) - Open-source MCP server enabling AI agents to inspect pods, events, logs, and manifests safely across Kubernetes clusters.

---

## SaaS / Hosted Platforms

* [Datadog Bits AI (Autonomous SRE Agent)](https://datadoghq.com) - Autonomous AI observability copilot embedded across Datadog that investigates alerts, correlates telemetry and deployments, summarizes incidents, and proposes code fixes.
* [Resolve AI](https://resolve.ai) - Autonomous AI production engineer that investigates alerts, navigates codebases and live telemetry, and resolves live production incidents across cloud environments.
* [Traversal](https://traversal.com) - Autonomous AI SRE and root-cause investigation platform correlating telemetry, code changes, and system topology to pinpoint and resolve complex production incidents.
* [Shoreline.io (NVIDIA)](https://shoreline.io) - Real-time incident automation and fleet remediation platform enabling SREs and AI agents to debug across clusters and automate recurring incident fixes.
* [Rootly AI](https://rootly.com) - AI-native incident management and on-call platform automating alert triage, Slack/Teams war-room coordination, root-cause timelines, and retrospectives.
* [Incident.io](https://incident.io) - Modern incident management platform featuring AI-assisted incident summaries, on-call triage, Slack/Teams workflows, and post-incident learning.
* [BigPanda](https://bigpanda.io) - AI-powered IT operations and event correlation platform turning noisy infrastructure alerts into actionable incidents with probable root-cause insights.
* [Moogsoft (Dell Technologies)](https://moogsoft.com) - Enterprise AI-driven observability and AIOps platform specializing in alert noise reduction, algorithmic correlation, and early anomaly detection.
* [PagerDuty AIOps & Advance](https://pagerduty.com) - Event intelligence and generative AI incident response suite reducing alert fatigue, surfacing probable root causes, and automating remediation steps.
* [Dynatrace Davis AI](https://dynatrace.com) - Hypermodal AI engine combining causal, predictive, and generative AI with Smartscape topology for deterministic root-cause analysis and automated workflows.
* [Cleric](https://cleric.io) - Autonomous AI SRE agent that investigates production alerts, forms and tests hypotheses against live telemetry and code, and delivers root-cause findings in Slack.
* [Sherlocks.ai](https://sherlocks.ai) - Autonomous AI incident investigator connecting to observability tools, GitHub, and cloud infrastructure to isolate root causes within minutes.
* [NeuBird (Hawkeye)](https://neubird.ai) - Agentic AI SRE assistant built on neuro-symbolic AI to diagnose cloud and application incidents across AWS, Kubernetes, and observability stacks.
