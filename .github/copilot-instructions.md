# GitHub Copilot instructions — dtmgd

`dtmgd` is a `kubectl`-style Go CLI for Dynatrace Managed (self-hosted) clusters.
It reads by default. Its only writes are Settings 2.0 objects and the cluster
ActiveGates' auto-update, and only through a context whose `safety-level`
allows them; every context starts `readonly`.

Read [AGENTS.md](../AGENTS.md) before changing code: architecture, how to add a
command, the testing rules, CI and releases. For using the CLI, see
[skills/dtmgd/SKILL.md](../skills/dtmgd/SKILL.md).
