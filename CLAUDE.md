# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This folder hosts the `sourcegraph-explorer` plugin — a Claude Code skill for searching and reading Databricks source code remotely via Sourcegraph, without needing to clone repos locally.

The `universe-dev` symlink points to a local clone of the Databricks universe monorepo for reference, but the primary workflow is using Sourcegraph to search code at https://sourcegraph.prod.databricks-corp.com.

## How It Works

Three shell scripts (`sg-search`, `sg-read`, `sg-cookie-refresh`) wrap the Sourcegraph streaming search API, GraphQL file API, and browser cookie extraction. They authenticate via session cookies stored in `/tmp/sg_cookie.txt`. After first-time setup (`/sourcegraph-setup`), scripts are available on PATH via `~/.local/bin/`.

The skill (`/sourcegraph-explorer`) teaches Claude the iterative search-read-follow methodology for tracing through the codebase to answer questions.

## Quick Reference

```bash
# Refresh auth cookies (run this first, or when cookies expire)
sg-cookie-refresh

# Search code
sg-search "query repo:databricks-eng/universe count:10"

# Read a file (with optional line range)
sg-read databricks-eng/universe path/to/file.scala [start_line] [end_line]
```

## Cookie Refresh

Auth uses session cookies extracted from the user's browser (Arc, Chrome, or Safari — auto-detected). Run `sg-cookie-refresh` to refresh. If it reports EXPIRED, log into Sourcegraph in the browser first.

## Repositories

- **databricks-eng/universe** — Services, APIs, frontend, infrastructure, protos
- **databricks-eng/runtime** — Spark runtime (DBR), cluster management, execution engine

## Plugin Structure

```
.claude-plugin/plugin.json         — Plugin manifest
skills/sourcegraph-explorer/       — Main skill (search methodology)
skills/sourcegraph-setup/          — First-time setup skill
bin/sg-search                      — Sourcegraph code search (symlinked to ~/.local/bin/)
bin/sg-read                        — Sourcegraph file reader (symlinked to ~/.local/bin/)
bin/sg-cookie-refresh              — Extract auth cookies from browser (symlinked to ~/.local/bin/)
universe-dev/                      — Symlink to local universe clone (optional reference)
```
