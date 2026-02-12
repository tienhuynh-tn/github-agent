# github-agent

This repository introduces the **Model Context Protocol (MCP)** and how it can be used to build agent workflows that interact with GitHub.

## What is Model Context Protocol (MCP)?

Model Context Protocol is an open protocol that standardizes how AI models connect to external tools and data sources.

With MCP, a model can:
- Discover available tools and resources
- Read structured context from local or remote systems
- Execute actions safely through explicit tool interfaces

In short, MCP acts as a common interface layer between an AI assistant and the systems it needs to work with.

## Why MCP matters for GitHub agents

A GitHub-focused agent often needs to:
- Create repositories
- Read and write files
- Open pull requests
- Review issues and code

MCP enables these capabilities through typed tool calls rather than ad hoc prompts, making automations more reliable, auditable, and repeatable.

## Core MCP concepts

- **Server**: Exposes tools/resources (for example, GitHub operations)
- **Client**: Connects to one or more MCP servers
- **Tools**: Callable actions (for example, `create_repository`, `create_or_update_file`)
- **Resources**: Readable context objects (files, docs, structured data)

## Typical flow

1. The agent connects to an MCP server.
2. The agent inspects available tools/resources.
3. The model decides which tool to call.
4. The server executes the action and returns structured results.
5. The model uses those results to continue the task.

## How to connect with GitHub MCP using Codex

This section explains how to connect Codex to GitHub through MCP and use it safely for real repository operations.

### 1. Prerequisites

Before connecting:
- A GitHub account
- Access to Codex (desktop or environment with MCP support)
- A GitHub Personal Access Token (PAT)

Recommended token scopes:
- `repo` for repository read/write operations
- `read:org` if you need organization-level access
- `workflow` only if you will manage Actions workflows

Use the minimum scopes your workflow needs.

### 2. Configure GitHub MCP in Codex

In Codex, add or enable a GitHub MCP server/integration and authenticate using your PAT.

General setup pattern:
1. Open Codex MCP/Integrations settings.
2. Add GitHub MCP server (or enable it if already present).
3. Provide your GitHub token securely.
4. Save and reload the MCP connection.

After setup, Codex should expose GitHub tools such as:
- `get_me`
- `create_repository`
- `get_file_contents`
- `create_or_update_file`
- `list_pull_requests`
- `create_pull_request`

### 3. Verify the connection

Run a low-risk check first:
- Call `get_me` to confirm the authenticated GitHub identity.
- Call a read-only repository method (for example `get_file_contents`) on a repo you can access.

If these work, your MCP connection is active.

### 4. First write operation (safe test)

Use a small write action to confirm permissions:
1. Create a test repository, or use a sandbox repository.
2. Add/update a simple file like `README.md`.
3. Verify commit and file content on GitHub.

This confirms authentication, scopes, and branch write access.

### 5. Practical workflow in Codex

A reliable GitHub MCP workflow:
1. Read context (`get_file_contents`, issue/PR details).
2. Plan minimal change.
3. Apply change with `create_or_update_file` (or multiple file push tools).
4. Validate by reading files back.
5. Open/update PR if needed.

This keeps actions auditable and deterministic.

### 6. Security guidelines

- Never hardcode PATs in repositories.
- Store credentials in secure secret storage only.
- Rotate tokens regularly.
- Use short-lived or least-privilege tokens where possible.
- Restrict production repo access for experimentation.

### 7. Troubleshooting

Common issues and fixes:
- **403 Resource not accessible by token**: token scopes are insufficient, or org policy blocks action.
- **Repository not found**: wrong owner/repo, missing access, or private repo permissions.
- **Branch update failures**: branch protection rules require PR flow.
- **Tool unavailable in Codex**: GitHub MCP server not enabled or not authenticated.

When debugging, start with read-only calls and then move to write calls.

## Example use case in this repo

This repository itself was created by calling GitHub MCP tools to:
1. Create a repository named `github-agent`
2. Add and update this `README.md`

## Benefits

- Standardized integration pattern across tools
- Better reliability than free-form command generation
- Easier permission and security boundaries
- Cleaner multi-tool orchestration for autonomous workflows

## Learn more

- Model Context Protocol: https://modelcontextprotocol.io
- MCP specification: https://spec.modelcontextprotocol.io
- GitHub docs (PATs): https://docs.github.com/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
