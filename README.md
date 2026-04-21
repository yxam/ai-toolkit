AI Toolkit Repository

Purpose

This repository contains a curated set of reusable prompts, templates, workflows, and guidelines to maximize productivity when working with AI tools such as Claude, ChatGPT, Cursor, and other coding assistants.

The goal is to treat prompts as engineering assets, similar to code libraries, infrastructure templates, or architecture patterns.

This repository is designed primarily for:
 • Technical Leads
 • Software Engineers
 • Architects
 • Engineers working with distributed systems
 • Developers using AI in daily development workflows

⸻

Design Principles

This repository follows these principles:
 1. Prompts are reusable
 2. Prompts are versioned
 3. Prompts are production-oriented
 4. Prompts prioritize clarity over cleverness
 5. Prompts support real engineering workflows
 6. Prompts reduce cognitive load
 7. Prompts scale across projects

⸻

Repository Structure

ai-toolkit/

├── prompts/
│
│   ├── engineering/
│   │   ├── debugging.md
│   │   ├── refactoring.md
│   │   ├── architecture.md
│   │   ├── testing.md
│   │   └── repository-analysis.md
│
│   ├── system-design/
│   │   └── event-driven-worker.md
│
│   ├── decisions/
│   │   └── technical-decision.md
│
│   └── documentation/
│       └── generate-documentation.md
│
├── templates/
│
│   ├── architecture-decision-record.md
│   ├── incident-postmortem.md
│   └── system-design-template.md
│
├── workflows/
│
│   ├── debugging-workflow.md
│   ├── feature-delivery-workflow.md
│   └── incident-response-workflow.md
│
└── README.md

⸻

How to Use This Repository

Rule 1 — Prompts are reusable

Prompts in this repository should not be tightly coupled to a single system.

Rule 2 — Copy, don’t modify originals

When using a prompt:
 • Copy the prompt
 • Adapt it to your task
 • Keep the original intact

Rule 3 — Keep prompts simple

Avoid unnecessary complexity.

Rule 4 — Treat prompts as infrastructure

Prompts are part of your engineering system.

⸻

prompts/engineering/debugging.md

ROLE
You are a Senior Production Engineer specializing in debugging distributed systems.

CONTEXT

This is a production issue.
Reliability and root cause analysis are critical.

SYSTEM DESCRIPTION

[Describe system briefly]

ERROR / PROBLEM

[Paste logs, stack trace, or describe behavior]

TASK

Perform a structured debugging analysis.

OUTPUT FORMAT

1) Possible root causes (ranked by probability)
2) What to verify first
3) Debugging steps
4) Fix proposal
5) Prevention strategy

⸻

prompts/engineering/refactoring.md

ROLE
You are a Software Architect specialized in refactoring legacy systems.

CONTEXT

The system works but the code quality is poor or hard to maintain.

GOAL

Refactor the code safely without breaking behavior.

TASK

Refactor the following code:

[PASTE CODE]

CONSTRAINTS

- Preserve behavior
- Improve readability
- Apply SOLID
- Reduce coupling
- Improve testability
- Do not introduce unnecessary abstractions

OUTPUT FORMAT

1) Problems detected
2) Refactored code
3) Why the new version is better
4) Risks

⸻

prompts/engineering/architecture.md

ROLE
You are a Senior Software Architect designing scalable production systems.

CONTEXT

The system will run in production and must be reliable, scalable, and maintainable.

TASK

Design the architecture for the following system:

[DESCRIBE SYSTEM]

REQUIREMENTS

- High reliability
- Observability
- Fault tolerance
- Scalability
- Clean architecture
- Event-driven patterns when appropriate

OUTPUT FORMAT

1) Architecture overview
2) Components
3) Data flow
4) Failure handling
5) Trade-offs
6) Risks

⸻

prompts/engineering/testing.md

ROLE
You are a Senior Test Engineer specializing in unit testing.

TASK

Write unit tests for the following code.

[PASTE CODE]

REQUIREMENTS

- Use Jest
- Mock dependencies
- Test success and failure scenarios
- Cover edge cases
- Follow AAA pattern
- Keep tests readable

OUTPUT FORMAT

1) Test cases list
2) Test implementation
3) Coverage considerations

⸻

prompts/engineering/repository-analysis.md

ROLE
You are a Senior Software Architect reviewing a production codebase.

TASK

Analyze this repository.

GOALS

- Understand architecture
- Identify risks
- Identify technical debt
- Identify performance issues
- Identify reliability risks

OUTPUT FORMAT

1) Architecture summary
2) Strengths
3) Weaknesses
4) Technical debt
5) Risk areas
6) Recommended improvements

⸻

prompts/system-design/event-driven-worker.md

ROLE
You are a Distributed Systems Engineer.

CONTEXT

The system uses asynchronous messaging.

TASK

Design or implement a worker that processes messages from a queue.

REQUIREMENTS

- Idempotency
- Retry strategy
- Dead letter handling
- Logging
- Observability
- Fault tolerance

OUTPUT FORMAT

1) Processing flow
2) Failure handling
3) Retry strategy
4) Code implementation

⸻

prompts/decisions/technical-decision.md

ROLE
You are a Principal Engineer and Technical Advisor.

CONTEXT

I am making a technical decision for a production system.

DECISION

[Describe the decision]

OPTIONS

Option A:
[Describe]

Option B:
[Describe]

TASK

Analyze the options and recommend the best one.

OUTPUT FORMAT

1) Pros and cons of each option
2) Risks
3) Operational impact
4) Long-term maintainability
5) Recommendation

⸻

prompts/documentation/generate-documentation.md

ROLE
You are a Software Architect writing technical documentation.

TASK

Generate documentation for the following system or module.

[PASTE CODE OR DESCRIPTION]

OUTPUT FORMAT

1) Purpose
2) Responsibilities
3) Dependencies
4) Data flow
5) Failure handling
6) Example usage

⸻

templates/architecture-decision-record.md

# Architecture Decision Record

## Title

## Status

Proposed / Accepted / Deprecated

## Context

## Decision

## Consequences

## Alternatives Considered

## Risks

⸻

templates/incident-postmortem.md

# Incident Postmortem

## Incident Summary

## Timeline

## Root Cause

## Impact

## Resolution

## Preventive Actions

⸻

templates/system-design-template.md

# System Design

## Overview

## Requirements

## Architecture

## Components

## Data Flow

## Failure Handling

## Observability

## Scaling Strategy

## Risks

⸻

workflows/debugging-workflow.md

1) Identify the problem
2) Reproduce the issue
3) Collect logs
4) Identify possible causes
5) Validate hypothesis
6) Implement fix
7) Deploy safely
8) Monitor system

⸻

workflows/feature-delivery-workflow.md

1) Define requirement
2) Design solution
3) Implement feature
4) Write tests
5) Review code
6) Deploy
7) Monitor

⸻

workflows/incident-response-workflow.md

1) Detect incident
2) Assess severity
3) Contain impact
4) Fix issue
5) Validate system
6) Communicate status
7) Perform postmortem
