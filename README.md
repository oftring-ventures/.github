# Oftring Ventures GitHub configuration

Shared GitHub metadata for the `oftring-ventures` organization.

Pull request review runs inside each repository as a Claude Code review job.
Repositories covered by the organization ruleset "Require Codex review gate"
publish that job under the required `codex_review / Codex review gate` context.
This repository holds no workflows and is excluded from that ruleset.

The shared Codex review workflow that used to live here was removed on
2026-12-11, after every caller had moved to the Claude review.
