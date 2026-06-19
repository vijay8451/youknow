---
name: rocket-snap-results
description: Fetch and compare Rocket team Satellite stream snap test results from Jenkins completion emails in Gmail. Use when the user asks for rocket team snap results, mailbox results for a snap, snap test comparison, or mentions snap numbers with rocket/sat-qe-jenkins test automation.
---

# Rocket team snap results (mailbox)

## User input

Ask **only for snap number(s)**. Do not ask for team, stack, or release unless the user volunteers them.

| User gives | Action |
|---|---|
| One snap (e.g. `191`) | Return full Rocket results for that snap |
| Two snaps (e.g. `191` and `189`) | Return results + comparison |
| More than two | Use the latest two for comparison; summarize all requested |

Defaults (do not ask):
- **Team:** Rocket
- **Release:** stream
- **OS:** rhel9
- **Snap format:** normalize `191` → `191.0`

If snap numbers are missing, ask: **"Which snap number(s)? (e.g. 191 or 191 vs 189)"**

Optional follow-ups only if the user asks: email summary, Jenkins deep-dive, ReportPortal failure details.

## Data source

Use **Gmail MCP** (`user-google-service`):
1. Read `search_emails` and `get_email` tool schemas first.
2. Search: `rocket stream snap: {version} rhel9 is completed`
3. Fetch full bodies with `get_email` for each matching completion email.

Expected Jenkins email subjects (one per stack/job type):
- `rocket/ipv4/stream-rhel9-component-trigger: Test Automation for stream snap: {version} rhel9 is completed`
- `rocket/ipv6/stream-rhel9-component-trigger: ...`
- `rocket/dualstack/stream-rhel9-component-trigger: ...`
- `rocket/ipv4/stream-rhel9-miscellaneous-trigger: Miscellaneous Test Automation for stream snap: {version} rhel9 is completed`
- `rocket/ipv6/stream-rhel9-miscellaneous-trigger: ...`

If a stack has no email, note **"not found in mailbox"** (do not fail the whole report).

## Parse results

From each email HTML table, extract per component:
- Component, Total, Passed, Failed, Skipped, Passed%
- ReportPortal link (`rp_link`)
- Jenkins job link (`job`)

Group output by stack:
1. IPv4 component-trigger (Audited + NonAudited)
2. IPv6 component-trigger (Audited + NonAudited)
3. Dualstack component-trigger
4. IPv4 miscellaneous (NonAuditedMisc)
5. IPv6 miscellaneous (NonAuditedMisc)

Flag components with **0 total tests** as **not run**.

## Single-snap report template

```markdown
# Rocket team — stream snap {version} rhel9

## Summary
- Email date(s): ...
- Stacks found: IPv4 component, IPv6 component, ...
- Approx. total failures: ...

## Results by stack
### IPv4 component-trigger
| Component | Total | Passed | Failed | Passed% | ReportPortal | Jenkins |
...

## Highest-failure areas
1. ...
2. ...

## Where to investigate failures
- ReportPortal: [links for top failing components]
- Jenkins: [trigger + component job links]
```

## Comparison template (two snaps)

Compare matching **component + stack** rows:

```markdown
# Rocket team — snap {new} vs snap {old}

## Executive summary
| Metric | Snap {old} | Snap {new} | Trend |
| Approx. total failures | | | |
| IPv4 component failures | | | |
| IPv6 component failures | | | |
| IPv4 misc failures | | | |
| IPv6 misc failures | | | |

## Regressions (more failures in newer snap)
| Component | Stack | Snap {old} | Snap {new} | Delta |

## Improved (fewer failures in newer snap)
| Component | Stack | Snap {old} | Snap {new} | Delta |

## Unchanged problem areas
- ...

## Not run in newer snap (ran in older)
- ...

## Investigation priority
1. [component] — [why] — [ReportPortal link]
```

Sort regressions by **delta (failed count increase)** descending.

## Investigation links

Prefer links from the email tables:
- **ReportPortal** — component `rp_link` (often pre-filtered to FAILED)
- **Jenkins** — per-component `job` link and parent `stream-rhel9-*-trigger` build

When comparing, link ReportPortal/Jenkins from the **newer snap** for regressions.

## Email summary (optional)

Only if the user asks to email the report:
1. Read `send_email` schema from `user-google-service`.
2. Send plain-text summary to the address they give (default: user's Red Hat email if known from context).
3. Confirm send with subject and recipient.

## Rules

- Execute searches and fetches yourself; do not tell the user to check mailbox manually.
- Do not use Jenkins MCP unless Gmail has no results for a requested snap.
- Do not ask for team — this skill is Rocket-only.
- Keep tables readable; highlight components with Passed% &lt; 90% or Failed &gt; 0.
- If snap emails are missing, state that QA may not have completed yet and mention the snap release/delay emails if found (`snap: {version}.0`, `Snap {version} — delayed`).
