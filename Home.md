# VoicePulse Documentation Hub

> [!NOTE]
> `docs/` is the **Single Source of Truth** for VoicePulse technical documentation. Updates merged to `main` are automatically mirrored to the GitHub Wiki.

## Architecture

- [C4 System Architecture & Container Diagrams](c4-architecture) — Level 1 system context and Level 2 container topology.
- [As-Built Design Patterns Blueprint (Epics 1–7)](design-patterns-blueprint) — GoF, Java 21, Hexagonal, and Epic 7 resilience pattern catalog.
- [Kafka Partitioning & Event Ordering Strategy](kafka-partitioning-and-ordering) — Topic topology, `callId` partition keys, and sequential consumption.
- [Netty Event-Loop Concurrency & Memory Safety](netty-event-loop-concurrency) — Non-blocking I/O, Virtual Thread offloading, and off-heap `ByteBuf` lifecycle.

## Benchmarks

- [Load Test Results & SLO Compliance Report](load-test-results) — Measured Gatling throughput, latency percentiles, Netty direct memory, and Kafka lag profiles.

## Domain

- [Disruption Hotline State Machine](disruption-hotline-state-machine) — Finite state machine and Java 21 sealed hierarchy for call sessions.
- [Airline Disruption Ticket Schema](disruption-ticket-schema) — Structured ticket contract, PostgreSQL 16 JSONB schema, and domain enums.
- [Telephony Invariants & Acoustic Guardrails](telephony-invariants) — Audio framing invariants, 25-word brevity rule, and phonetic PNR checks.

## Engineering

- [Automated CHANGELOG.md Maintenance](changelog-automation) — Keep a Changelog 1.1.0 & SemVer 2.0.0 automation on issue close.
- [Live Voice Demo Guide](live-demo-guide) — Turnkey `make demo` setup, sample PNR walkthrough, and barge-in verification.
- [Operational Metrics, SLIs & SLOs](metrics-and-slos) — Telemetry catalog, latency budgets, and service level objectives.
- [Engineering Quality Gates](quality-gates) — ArchUnit boundaries, 600-line ceiling, Spotless, and SpotBugs checks.
- [Release Pipeline & Branch Lifecycle](release-pipeline) — GitFlow branch invariants, release tagging, and `main`-to-`develop` sync.
- [SonarQube Static Analysis Setup](sonarqube-setup) — SonarQube configuration, secrets, and quality gate enforcement.
- [Testing Pyramid & Verification Strategy](testing-pyramid) — Unit, Testcontainers integration, and Netty `PARANOID` leak testing.

## RFCs

- [RFC-0001: Architecture Strategy](RFC-0001-VOICEPULSE) — High-throughput event-driven voice orchestration platform blueprint.
- [RFC-0002: AI Engineering & Tooling Blueprint](RFC-0002-VOICEPULSE) — Agentic SDD workflow, quality gates, and automation architecture.
- [RFC-0003: International Airline Disruption Hotline](RFC-0003-VOICEPULSE) — SkyWay Airlines business scenario and MCP tool boundaries.

## Epic Plans

- [Epic 1: Engineering Foundation & Tooling](epic-1-foundation-plan) — Maven multi-module scaffolding, Docker infra, and SDD setup.
- [Epic 2: Ingestion Voice Gateway](epic-2-gateway-plan) — Netty WebFlux WebSocket gateway and softphone echo loop.
- [Epic 3: Kafka Event Bus & Worker Pool](epic-3-kafka-plan) — High-throughput Kafka streaming and in-order `callId` workers.
- [Epic 4: Hexagonal Conversation Core](epic-4-conversation-plan) — Pure domain state machine, VAD, and conversational orchestrator.
- [Epic 5: Runtime MCP Tool Servers](epic-5-mcp-plan) — MCP tool integration and structured AI triage synthesis.
- [Epic 6: Operator Handoff & Web Console](epic-6-routing-console-plan) — PostgreSQL ticket persistence, Redis presence, and operator console.
- [Epic 7: 10,000 Concurrent Calls & Observability](epic-7-load-observability-plan) — Gatling load testing, Prometheus/OTel observability, and tuning.
- [Epic 8: Live Voice Pipeline & End-to-End Stack](epic-8-live-voice-pipeline-plan) — Live STT/TTS pipeline, outbound bot audio, and turnkey demo stack.

## Repository Governance

- [AGENTS.md — Engineering Directives](https://github.com/pedrazamiguez/voice-pulse/blob/main/AGENTS.md) — Inviolable hexagonal architecture, concurrency, and SDD rules.
- [ROADMAP.md — Project Roadmap](https://github.com/pedrazamiguez/voice-pulse/blob/main/ROADMAP.md) — Delivery status across Epics 1–8.
- [CHANGELOG.md — Release Changelog](https://github.com/pedrazamiguez/voice-pulse/blob/main/CHANGELOG.md) — Versioned history of VoicePulse changes.
- [README.md — Repository Overview](https://github.com/pedrazamiguez/voice-pulse/blob/main/README.md) — Quickstart, local setup, and project overview.
