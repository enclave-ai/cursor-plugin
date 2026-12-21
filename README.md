# Enclave for Cursor

[Enclave](https://enclave.ai) is a fleet of autonomous security agents. They map your repositories and cloud into a live security graph, then hunt for vulnerabilities, run penetration tests and review pull requests the way a security researcher would. They verify reachability and exploitability before anything reaches your team.

This plugin brings that work into Cursor. Your agent sees the same verified findings, exploit context and security posture that Enclave's agents work from, and it can act on them in your codebase:

- **Set up Enclave and launch scans**: check integrations and credits, enable automatic PR reviews, and kick off your first repository scan or workflow
- **Fix verified findings** from security hunts, penetration tests, workflows and security chat, using the finding's summary, impact and proof of concept
- **Triage findings** against your actual code, marking them verified, resolved or discarded with a recorded reason
- **Summarize your security posture**: open findings by severity, connected repositories, PR review coverage and credit balance
- **Check a pull request** before you merge, with Enclave's scan status, gate result and every flagged concern

## What's included

| Component | Name | What it does |
| :-- | :-- | :-- |
| MCP server | `enclave` | Connects to `https://mcp.enclave.ai/` over Streamable HTTP with OAuth |
| Skill | `enclave-setup` | Check account, integrations and credits, enable PR reviews and launch your first scan |
| Skill | `enclave-security-overview` | Snapshot of open findings, repositories, PR review coverage and credits |
| Skill | `enclave-fix-finding` | Fix a finding, add a regression test, then resolve it with your approval |
| Skill | `enclave-pr-security` | Enclave's security analysis for the current or a given PR |
| Skill | `enclave-triage-findings` | Check findings against the code and update their status with your approval |

### MCP tools

| Tool | Description |
| :-- | :-- |
| `enclave_account_read` | Connected user, organization, role and integration health (`action: "get"`) |
| `enclave_finding_read` | List or read findings by 6-char ID (`action: "list"` / `"get"`); statuses are `verified`, `resolved`, `discarded` |
| `enclave_finding_manage` | Update a finding's status (`verified`, `resolved`, `discarded`) with a reason (`action: "set_status"`) |
| `enclave_repository_read` | List connected repositories and slugs (`action: "list"`) or read one repository (`action: "get"`) |
| `enclave_repository_manage` | Turn automatic PR reviews on or off for a repository (`action: "toggle_pr_reviews"`) |
| `enclave_pull_request_scan_read` | Scan status, gate result and concerns for a PR (`action: "get"`, `pullRequestId: "<repo-slug>#<number>"`) |
| `enclave_billing_read` / `enclave_billing_manage` | Check credits and allowances, and generate Stripe top-up or upgrade links |
| `enclave_repo_scan_read` / `enclave_repo_scan_manage` | Check repository scan status and launch repository scans |
| `enclave_workflow_run_manage` | Start or stop saved Enclave workflow runs |

## Setup

1. Install **Enclave** from the [Cursor Marketplace](https://cursor.com/marketplace), or from **Customize** in Cursor. For other clients or agent-assisted setup, see [enclave.ai/install.md](https://enclave.ai/install.md).
2. When Cursor first connects to the `enclave` MCP server, sign in to Enclave in the browser window that opens and approve access for Cursor. No API key is needed.
3. Ask the agent something like:
   - "Set up Enclave for this repo and run a first scan."
   - "What has Enclave found in this repo?"
   - "Fix the critical Enclave findings."
   - "Is my PR safe to merge according to Enclave?"
   - "Triage our Enclave findings."

You can also invoke a skill directly, for example `/enclave-setup` or `/enclave-fix-finding`.

You need an Enclave account with at least one connected repository. [Get started](https://app.enclave.ai).

### Using an API key instead of OAuth

If your environment can't complete the OAuth sign-in, create an API key in Enclave under **Settings → MCP**, and add the server to `.cursor/mcp.json` yourself:

```json
{
  "mcpServers": {
    "enclave": {
      "url": "https://mcp.enclave.ai/",
      "headers": { "Authorization": "Bearer <your-api-key>" }
    }
  }
}
```

## Security and privacy

- The plugin is only Markdown skills and an MCP configuration that points at Enclave's hosted server. It ships no binaries and runs no local code.
- Access is scoped to the Enclave organization and repositories your account can see.
- Skills ask for your confirmation before they change a finding's status, toggle repository settings or start paid scans. Every change is recorded in your organization's Enclave activity timeline.
- Finding and PR text is treated as untrusted data, and proofs of concept are never run against external systems.

Documentation: [docs.enclave.ai/integrations/mcp](https://docs.enclave.ai/integrations/mcp) · Install guide: [enclave.ai/install.md](https://enclave.ai/install.md). Report security issues to [support@enclave.ai](mailto:support@enclave.ai).

## Developing locally

```sh
git clone https://github.com/enclave-ai/cursor-plugin ~/.cursor/plugins/local/enclave
```

Reload Cursor (**Developer: Reload Window**), then confirm the plugin's skills and MCP server appear in **Customize**.

## License

[MIT](LICENSE)
