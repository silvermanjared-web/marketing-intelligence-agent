![What changed since yesterday?](assets/cover.svg)

# Marketing intelligence agent

A campaign report changes overnight. I want to know which numbers moved, what the team should check, and which actions still need a decision.

This Python project brings briefing, health checks, file previews, and audit history into one place. It records what each operation reports so the next person can follow the work.

## Inspect the commands

~~~bash
npm test
python3 -m src.core.capabilities discover
~~~

The first command runs smoke, unit, and security tests. The second lists the registered capabilities. Use [the registry](src/core/capabilities.py) and [the receipt code](src/core/receipts.py) to check what each one does.

| Task | Capability | What to review |
| --- | --- | --- |
| Prepare a briefing | `intelligence.brief` | Which items need a decision? |
| Investigate a change | `health.scan` | Which sources were checked? |
| Review proposed moves | `files.organize.preview` | Which files would move? |
| Apply approved changes | `files.organize.apply` | Check the preview and the scope first. |
| Reconstruct a run | `system.audit` | Compare the recorded actions with the result. |

## Use the command line

[hub.py](hub.py) supports `briefing`, `scan`, `organize`, `mode morning`, and `audit`. Inspect local configuration and permissions before using connected services. The separate `clean --confirm` command changes files. Keep it out of a read-only review.

[Client integration](references/mcp-interoperability.md) · [AI reference](docs/ai-operating-system-reference.md) · [Marketing ops toolkit](https://github.com/silvermanjared-web/marketing-ops-toolkit)

[What you can verify](proof-points.md) · [Growth Architecture OS](https://github.com/silvermanjared-web/growth-architecture-os) · [Jared Silverman](https://github.com/silvermanjared-web) · [Repository relationships](FEDERATION.md) · [Security](SECURITY.md) · [Usage terms](USAGE.md)
