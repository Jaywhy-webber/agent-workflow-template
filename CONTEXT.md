# Project Context

{{PROJECT_DESCRIPTION}}

## What this repo is

{{WHAT_THIS_REPO_IS}}

Developed via the AFK agent workflow:

- GitHub issues as the work queue (PRD parent issues + sub-issues)
- Claude Code as the implementation agent
- Label-driven GitHub Actions as the orchestration layer

## Core architectural constraints

{{ARCHITECTURAL_CONSTRAINTS}}

## Glossary

- **PRD** — Product Requirements Document. A GitHub issue that describes a
  feature at the goal level and gets decomposed into sub-issues.
- **Sub-issue** — A leaf-level implementation task, child of a PRD.
- **AFK agent** — An autonomous Claude Code session triggered by a GitHub
  label, running in GitHub Actions.

## Architecture

See `docs/adr/` for recorded architectural decisions.
