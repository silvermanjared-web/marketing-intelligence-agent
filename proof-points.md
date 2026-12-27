# What the agent can show

If a lead count jumps, I want to know whether more people raised a hand or a CRM sync added contacts. The [event example](https://github.com/silvermanjared-web/growth-architecture-os/blob/main/07-data-dictionaries/lead-and-event-checks.md) shows how I separate those questions. The public agent demonstrates the briefing and review process with safe inputs.

- [Capability discovery](src/core/capabilities.py) lists the operations a client can request.
- [Receipts](src/core/receipts.py) record the outcome the operation reports.
- [The command line](hub.py) runs briefings, previews file moves, and checks configuration files and log volume.
- [Client guidance](references/mcp-interoperability.md) explains how to use the same contracts across tools.

Run `npm test` for smoke, unit, and security checks. A passing test verifies the example under its test conditions. A production CRM connection would need its own verification.
