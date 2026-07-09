---
name: detail-tickets
kind: atomic
description: >
  Produce developer-ready tickets from a Technical Design, supplemented by any
  additional sources the user provides (stories, specs, diagrams, notes). Each
  ticket must contain every detail needed to implement it without reference to
  any other document. Supports two modes: decompose a TD into tickets, or detail
  a single specific ticket.
---

# Detail Tickets

## The goal

Produce tickets so complete and unambiguous that they can be handed to a coding
agent or a developer with no prior context and implemented correctly. 
The ticket itself must contain everything they need to develop the task.

If no source material is provided at all, or if any Requirement would require
you to invent or assume a detail not stated in the sources, stop and ask before
writing it. Ask one targeted question at a time, state your best assumption or
recommendation, and wait for an answer before continuing. Do not invent details.

Each ticket must represent a single independently testable and deployable change.
If a ticket's acceptance criteria span more than one concern (e.g. both an API
endpoint and a background job, or both provisioning infrastructure and
implementing business logic), split it and confirm the split with the user before
detailing.

## Two modes

Use **Mode A** when the user asks to break down, decompose, or create all tickets
from a source. Use **Mode B** when the user names a specific piece of work or asks
for a single ticket.

### Mode A: Break down into tickets

1. Read the sources and propose a numbered list of ticket titles with one-line
   descriptions.
2. Ask: "Are these right? Want to add, remove, split, or merge any?" Do not
   proceed until confirmed.
3. Ask: "Would you like the tickets one at a time or all at once?"
4. Detail each ticket using the rules below, delivering them in the agreed way.

### Mode B: Detail a single ticket

The user asks for a single ticket. Compose one ticket using the rules below.

## What a complete ticket contains

Tickets will be copied directly into Jira. Format anything that should be code
as a code block so it pastes correctly.

Each ticket has these fields — all required, each specific enough to implement
from without any other document:

- **Context** — why this work is needed, where it fits, and what completing it
  achieves.
- **Requirements** — everything needed to implement the ticket. Order
  requirements as: output contract first (the shape of what this ticket
  produces), then inputs and dependencies, then constraints and error cases.
  Requirements describe contracts and observable behaviour, not internal
  implementation steps.
- **Acceptance criteria** — Given/When/Then scenarios, each with a named
  scenario title describing the behaviour being tested (e.g. "Scenario:
  Transaction ID is displayed for log correlation"). Keep each line to a single
  condition (no "or"). Reference observable behaviour: status codes, response
  shapes, headers, error conditions, state changes. Include scenarios for
  non-functional concerns where relevant — for example, accessibility, analytics,
  monitoring and alerting.

## Review

Before presenting to the user, spawn a subagent that receives ONLY the ticket
(not the TD or source docs). The subagent checks:

1. **Completeness** — are all relevant sections present? Is there enough detail
   to implement without referring to another document?
2. **Implementability** — reading the ticket cold, is there anything unclear,
   missing, or ambiguous?
3. **Over-specification** — does the ticket prescribe internal implementation
   steps rather than contracts and observable behaviour?

The subagent must return either **PASS** or a numbered list of gaps. If gaps
are returned, resolve them with the user before finalising the ticket.
