---
name: detail-tickets
kind: atomic
description: >
  Produce developer-ready tickets from whatever the user provides — a Technical
  Design, an OpenAPI spec, a sequence diagram, a written description, or any
  combination. Each ticket must contain every detail needed to implement it
  correctly without reference to any other document. Supports two modes: decompose
  an entire TD into tickets, or detail a single specific ticket.
---

# Detail Tickets

## The goal

Produce tickets so complete and unambiguous that they can be handed to a coding
agent or a developer with no prior context and implemented correctly on the first
attempt. The ticket itself must contain everything they need to develop the task.

If no source material is provided at all, or if you cannot write every
Requirements field without inventing a value, interview the user before
proceeding. Ask one targeted question at a time, state your best assumption or
recommendation, and wait for an answer before continuing. Do not invent details.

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

The user asks for a single ticket. If the work touches more than one
independently deployable or testable concern, suggest splitting with specific
titles and confirm before proceeding. Otherwise compose one ticket using the
rules below.

## Formatting

Tickets will be copied directly into Jira. Format anything that should be code
as a code block so it pastes correctly without manual reformatting.

## What a complete ticket contains

Each ticket has these fields — all required, each specific enough to implement
from without any other document:

- **Context** — why this work is needed, where it fits.
- **Benefit** — what completing this ticket achieves for the user or service.
- **Requirements** — everything needed to implement the ticket: component (named
  in the sources), contract, functional requirements, error handling,
  security/crypto requirements; and where applicable, API details (method, path,
  request/response shapes, status codes, headers), infrastructure (resource
  type, configuration, IAM permissions), and data model details (fields, types,
  keys, TTLs, enums).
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

1. **Completeness** — are all relevant sections present? If it touches an API, is
   the full spec there? If it writes data, is the model complete?
2. **Implementability** — reading the ticket cold, is there anything unclear,
   missing, or ambiguous? Could a developer implement this without asking a
   question?

The subagent must return either **PASS** (no gaps) or a numbered list of gaps.
If gaps are returned, present them to the user and agree on how to resolve each
one before presenting the ticket.
