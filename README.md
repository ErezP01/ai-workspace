# ai-workspace

## CTI knowledge base bootstrap prompt

**Latest version: v3 (22 December 2026).** The file below is always the current version.

[`cti-kb-bootstrap-prompt-v3.md`](cti-kb-bootstrap-prompt-v3.md) is a single prompt for Claude Code that
sets up a long-lived threat-intelligence knowledge base in a GitLab repository:

- research threads (each analyst and Claude on their own linked page), findings, methods, reports, dossiers and sources with a strict frontmatter schema
- `kb`, a Python CLI (stdlib + PyYAML): formatter, validator, link checker, property queries, lint, trace, indexes
- `CLAUDE.md`, Claude Code hooks, skills and subagents
- GitLab MCP / `glab` / REST integration, issue and MR templates, labels, CODEOWNERS, CI
- Obsidian config, templates and Bases views
- an end-to-end acceptance test on temporary fictional data that is never committed

It is written for an airgapped environment. Paste everything below the line in the file into
Claude Code at the root of a fresh clone of the target GitLab project.

All sample names, handles, domains and IPs in it are fictional.
