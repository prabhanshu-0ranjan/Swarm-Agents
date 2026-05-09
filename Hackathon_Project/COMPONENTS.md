# SwarmSRE - Component Breakdown

## Overview

SwarmSRE is an AI-powered multi-agent incident response platform. When a production incident occurs, a swarm of specialized AI agents collaborates to triage, research, and propose fixes — with human approval before deployment.

---

## System Flow (End to End)

1. Incident triggered (Prometheus/Grafana webhook or manual via dashboard)
2. Event ingested through Azure Load Balancer → Azure Event Hubs
3. Spring Boot service consumes the event asynchronously
4. AI Orchestrator initializes the agent swarm
5. Agents (Triage → Researcher → Fix-IT) collaborate via LLM + tool calls
6. Each agent step is broadcast to the frontend via WebSocket in real-time
7. Final proposed fix displayed to SRE team with diff view
8. Human approves → PR created in GitHub / config deployed

---

## Components

### 1. Ingestion Layer

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Load Balancer | Azure Load Balancer | Route incoming incident webhooks |
| Event Hub | Azure Event Hubs (Kafka protocol) | Async event queue; decouples ingestion from processing |

**Inputs:** Prometheus/Grafana webhooks, manual triggers from dashboard (HTTP JSON)
**Outputs:** Incident event payload delivered to consumers

---

### 2. Backend Orchestration (Spring Boot)

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Event Listener | `@KafkaListener` (Spring Kafka) | Consume incident events from Event Hubs |
| AgentService | Spring Component | Receives incident payload, manages agent lifecycle and handoffs |
| Spring AI Orchestrator | Spring AI (`ChatClient`) | Sends prompts + tool schemas to LLM, handles the tool-call loop |
| Java Tool Beans | `@Bean @Description` methods | Executable tools the LLM can invoke: `fetchLogs`, `queryMetrics`, `searchDocs` |
| WebSocket Controller | Spring WebSocket (STOMP/SockJS) | Broadcasts agent state changes and results to connected frontend clients |

**Key Flow:**
```
consume(incidentPayload)
  → AgentService.handleIncident(payload)
    → chatClient.prompt().user("Analyze INC-001").call()
      → LLM decides to use a tool (e.g., fetchLogs)
        → Tool executes JDBC query against PostgreSQL
          → Result appended to context, LLM drafts resolution
            → broadcast(ChatResponse) via WebSocket
              → Trigger next agent in swarm
```

---

### 3. AI Agent Swarm

| Agent | Role | Tools Available | Triggers Next |
|-------|------|----------------|--------------|
| **Triage Agent** | Classifies severity, identifies affected service, determines investigation direction | fetchLogs, queryMetrics | Researcher |
| **Researcher** | Deep-dives into logs, searches GitHub history for related PRs, queries documentation | fetchLogs, searchDocs, queryGitHistory | Fix-IT Agent |
| **Fix-IT Agent** | Proposes code/config fix, generates a diff, drafts a PR | createPR, generateDiff | — (awaits human approval) |

**LLM Backend:** Azure AI Foundry (GPT-4o / DeepSeek endpoint)
**Agent SDK:** Azure AI Agents SDK (multi-agent coordination)
**RAG Support:** Azure AI Search for runbook/documentation retrieval
**Memory:** Azure Cosmos DB for persisting agent context across incidents

---

### 4. Data & Memory Layer

| Component | Technology | Purpose |
|-----------|-----------|---------|
| System Logs | Azure PostgreSQL | Stores production logs (stack traces, error messages, metrics) — mock data for demo |
| Agent Memory | Azure Cosmos DB | Persists past incident context, agent decisions, and learnings |
| Documentation Index | Azure AI Search | Indexes runbooks and docs for RAG retrieval |

---

### 5. Frontend (Control Plane)

| Component | Technology | Purpose |
|-----------|-----------|---------|
| SRE Dashboard | Next.js / React | Main control plane — single page app |
| System Health Panel | React component | Displays CPU, MEM, disk metrics in real-time |
| Live Logs Panel | React + WebSocket | Streaming log output from the incident |
| Agent Swarm Graph | React (node visualization) | Visual representation of agents: Incident Center → Triage → Researcher → Fix-IT |
| Proposed Fix Panel | React (diff view) | Shows the proposed code/config change as a diff |
| Approve & Deploy | React + API call | Human-in-the-loop button — triggers PR creation or config deployment |
| Status Bar | React + WebSocket | Real-time agent activity messages at the bottom |

---

### 6. External Integrations

| System | Integration Point | Purpose |
|--------|-------------------|---------|
| GitHub | REST API / Octokit | Target for auto-generated PRs and fixes |
| Prometheus / Grafana | Webhooks | Source of incident alerts that trigger the system |

---

## Tech Stack Summary

| Layer | Technologies |
|-------|-------------|
| Backend | Java 17+, Spring Boot 3.x, Spring AI, Spring Kafka, Spring WebSocket |
| AI | Azure AI Foundry (GPT-4o / DeepSeek), Azure AI Agents SDK, Azure AI Search |
| Data | Azure PostgreSQL, Azure Cosmos DB |
| Messaging | Azure Event Hubs (Kafka protocol) |
| Frontend | Next.js, React, WebSocket (STOMP/SockJS) |
| Integrations | GitHub API, Prometheus/Grafana webhooks |
| Infrastructure | Azure Cloud |

---

## Open Questions / Decisions Needed

- [ ] Which LLM model for each agent? (GPT-4o for all, or DeepSeek for cheaper/faster tasks like triage?)
- [ ] How to handle agent failures or timeouts mid-swarm? (retry, skip, fallback?)
- [ ] What mock data to seed in PostgreSQL for the hackathon demo?
- [ ] How does "Approve & Deploy" execute? (GitHub API PR merge? Direct config push? Terraform apply?)
- [ ] Agent memory scope: per-incident only, or global learning across all incidents?
- [ ] Agent handoff mechanism: sequential pipeline, or can agents run in parallel?
- [ ] Authentication: how does the dashboard authenticate SRE users?
