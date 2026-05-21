# Evaluation Report — {AGENT ROLE}

One per crew agent per run. The agent's domain findings against the steward
footage. Must pass the Enforcer before reaching the Director. See `docs/5`
and `docs/6`.

---

**Agent:** {timeline_keeper | status_tracker | theme_guardian | reader_proxy |
pacing_monitor | ...}
**Run evaluated:** {n}
**Inputs:** {which steward outputs + the PGN}
**Date:** {YYYY-MM-DD}

---

## Domain declaration

**Domain:** {the one domain this agent owns}
**Scope of this evaluation:** {what was assessed, confirmed in-lane}

## Findings

In-domain only. Every factual claim sourced. Number them.

### Finding 1 — {short title}
- **What:** {the issue}
- **Where:** {steward output + move(s)}
- **Source:** {file / move / canon line that grounds the claim}
- **Severity:** {canon violation (error) | editorial issue (creative fork) |
  note}

### Finding 2 — {short title}
- **What:** {...}
- **Where:** {...}
- **Source:** {...}
- **Severity:** {...}

## Deferred items

Out-of-lane things noticed, handed to the right specialist — not judged here.

| Item | Deferred to | Reason |
|------|-------------|--------|
| {observation} | {agent} | {why it is their domain} |

## Process log

```
============================================================
PROCESS LOG
============================================================
Agent: {role}
Task: {brief task description}
Timestamp: {YYYY-MM-DDThh:mm}

QUERY LOG:
  -> {source}: {query}
     Response: {summary}

DOMAIN DECLARATION:
  Domain: {domain}
  Task: {what you are doing}
  In domain: {yes/no}
  Justification: {why this is your lane}

SOURCE ATTRIBUTION:
  Claim: {statement}
    Source: {file path / move / canon line}

DEFERRED ITEMS:
  -> {specialist}: {item}
     Reason: {why it is their domain}

OUTPUT:
  Confidence: {high | medium | low}
  Caveats: {any limitations}
============================================================
```
