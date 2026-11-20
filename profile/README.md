<img src="https://raw.githubusercontent.com/xdev-asia/xdev-ui/main/assets/brand/xdev-icon-512.png" alt="" width="64" height="64">

# xDev

AI coding agents on one server, through a delivery pipeline, worked with from a browser. **[xdev.asia](https://xdev.asia)**

The page is a VS Code workbench: the editor, files, search, git, language servers and terminals come from a real
VS Code server. xDev adds sessions, agent terminals, runs with their gates, approvals and agent accounts.

> Status: early. The `xdev` repo started again on 2026-11-17 around a VS Code server. There is no release yet.

## Shape

```mermaid
flowchart LR
  B["Browser: xDev page, VS Code workbench"] -->|HTTPS| G["Gateway in xdevd: pairing, roles"]
  G -->|"/vscode/*, Operator or above"| V["VS Code server, a container per project"]
  G -->|"/api/*"| D["xdevd: agent CLIs in PTYs, hooks, accounts, runs, gates, approvals"]
  D --> A["Claude Code, Codex, Gemini CLI"]
```

- Only an Operator or above reaches the VS Code server, since it gives a shell. Viewers and Approvers see the xDev
  views.
- Agent tokens and API keys stay with `xdevd`. The VS Code server never sees them.

## Repositories

| Repo | What | License |
|---|---|---|
| [xdev](https://github.com/xdev-asia/xdev) | `xdevd` daemon, `xdev` CLI and the web workbench | Apache-2.0 |
| [xdev-ui](https://github.com/xdev-asia/xdev-ui) | Design tokens, React components and logo files: `@xdev-asia/ui` ([ui.xdev.asia](http://ui.xdev.asia/)) | Apache-2.0 |
| [ai-router](https://github.com/xdev-asia/ai-router) | One place for the provider keys of every xDev system. The SDKs only change base URL and key | none yet |
| [vscode-ai-profiles](https://github.com/xdev-asia/vscode-ai-profiles) | xDev AI for VS Code and code-server: Claude Code, Codex and Gemini CLI accounts, API profiles, chat | Apache-2.0 |
| [cleaner-for-xdev](https://github.com/xdev-asia/cleaner-for-xdev) | Cleaner for xDev: a native macOS disk analyzer and safe cleaner for developer machines | MIT |
| [site](https://github.com/xdev-asia/site) | The website at [xdev.asia](https://xdev.asia) | none yet |

## Principles

- Agents work in git worktrees. Nothing reaches your branch without your review.
- Secrets stay with the daemon, never in the IDE's container.
- Bring your own agent CLIs and accounts.
- Policy is checked by the system, not by a prompt.
