# Static

A Claude Code plugin for searching and exploring Databricks source code via Sourcegraph — without cloning 30GB+ repos locally.

## What it does

Static gives Claude the ability to search and read code in the Databricks monorepos (`universe` and `runtime`) through Sourcegraph. When you ask a question like "How does cluster creation work?" or "Why can't customers resize a warehouse below X?", Claude will iteratively search, read files, and trace through the code to find the answer — the same grep-read-grep-read loop you'd do locally, but without needing a local clone.

## Install

```bash
claude plugin add /path/to/static
```

Or from the marketplace:

```bash
claude plugin add static
```

Then run the one-time setup:

```
/sourcegraph-setup
```

This will:
1. Install the `cryptography` Python package (for cookie decryption)
2. Symlink the `sg-search`, `sg-read`, and `sg-cookie-refresh` scripts to `~/.local/bin/`
3. Extract your Sourcegraph session cookies from your browser (Arc, Chrome, or Safari)
4. Verify everything works with a test search

**Prerequisite:** You must be logged into [Sourcegraph](https://sourcegraph.prod.databricks-corp.com) in your browser before running setup.

## Usage

Just ask questions about the Databricks platform. The skill activates automatically when you ask about internals, service architecture, error causes, feature limitations, etc.

**Example prompts:**
- "How does the cluster creation API work?"
- "What limits exist on SQL warehouse sizing?"
- "Why do customers see 'workspace limit exceeded'?"
- "How do the billing and metering services interact?"
- "What feature flags gate serverless compute?"

You can also use the tools directly:

```bash
# Search code
sg-search "ClusterCreateRequest repo:databricks-eng/universe lang:scala count:10"

# Read a file
sg-read databricks-eng/universe proto/clusters/v1/clusters.proto

# Read specific lines of a large file
sg-read databricks-eng/runtime sql/core/src/main/scala/SomeFile.scala 50 150
```

## Authentication

Static authenticates via browser session cookies (Sourcegraph access tokens are admin-disabled on our instance). Cookies are extracted from your browser's local database and stored at `/tmp/sg_cookie.txt`.

If you get auth errors or empty results, refresh your cookies:

```bash
sg-cookie-refresh
```

If that reports EXPIRED, log into [Sourcegraph](https://sourcegraph.prod.databricks-corp.com) in your browser and run it again.

Supported browsers: Arc, Chrome, Safari (auto-detected, or pass `arc`/`chrome`/`safari` as an argument).

## Repositories

| Repo | Contents |
|------|----------|
| `databricks-eng/universe` | Services, APIs, frontend, infrastructure, proto definitions, feature flags |
| `databricks-eng/runtime` | Spark runtime (DBR), cluster components, execution engine |

## Skills

| Skill | Description |
|-------|-------------|
| `/sourcegraph-explorer` | Activated automatically — teaches Claude the iterative search methodology |
| `/sourcegraph-setup` | One-time setup (run this after installing the plugin) |
