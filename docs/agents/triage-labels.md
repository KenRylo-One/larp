# Triage Labels

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual label strings used in this repo's issue tracker (`larpcity/larp`).

| Label in mattpocock/skills | Label in our tracker    | Meaning                                                              |
| -------------------------- | ----------------------- | -------------------------------------------------------------------- |
| `needs-triage`             | `triage`                | Needs initial triage / categorization                                |
| `needs-info`               | `issue:reporter-action` | Awaiting a specific reproduction detail or current-build result      |
| `ready-for-agent`          | `issue:investigate`     | Concrete repro, diagnostic lead, or decision to check                |
| `ready-for-human`          | `issue:investigate`     | Concrete repro, diagnostic lead, or decision to check                |
| `wontfix`                  | `wontfix`               | Will not be worked on                                                |

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the corresponding label string from this table.

`ready-for-agent` and `ready-for-human` share one label. The tracker does not tell them apart. Use `needs-logs` together with `issue:reporter-action` when the missing information is `zip-logs`, `play.log`, or a DRED log.

Edit the "Label in our tracker" column to match whatever vocabulary you actually use.
