# Paircraft for Claude Code and Codex

[Paircraft](https://paircraft.ai) runs AI-assisted coding interviews. This plugin connects your agent to Paircraft's MCP server at `https://paircraft.ai/mcp` and adds four skills:

| Skill | For |
| --- | --- |
| `paircraft-basics` | Workspace, access, limits and safety rules |
| `author-assessment` | Drafting and editing assessments |
| `invite-candidates` | Adding candidates, sending and revoking invitations |
| `review-interviews` | Reading reviews and evidence, asking the reviewer, recording decisions |

You need a Paircraft account and workspace. Full guide: [paircraft.ai/docs/agents](https://paircraft.ai/docs/agents/).

## Install

**Claude Code**

```sh
claude plugin marketplace add paircraft-ai/paircraft-agent
claude plugin install paircraft@paircraft
```

Restart Claude Code, run `/mcp`, choose `plugin:paircraft:paircraft` and sign in. Update with `claude plugin update paircraft@paircraft`.

**Codex**

```sh
codex plugin marketplace add paircraft-ai/paircraft-agent
```

Then install Paircraft from the Plugins tab in the ChatGPT desktop app, or with `/plugins` in the Codex CLI. Update with `codex plugin marketplace upgrade paircraft`.

**Server only, without skills**

```sh
claude mcp add --transport http paircraft https://paircraft.ai/mcp
codex mcp add paircraft --url https://paircraft.ai/mcp && codex mcp login paircraft
```

In Claude, add `https://paircraft.ai/mcp` as a custom connector. In ChatGPT, add it under **Plugins** as a custom MCP server. The [guide](https://paircraft.ai/docs/agents/#connect-your-agent) also covers Cursor, VS Code, Antigravity, Devin Desktop, Zed and other MCP clients.

## Access

When you sign in, you choose one workspace and **Read only** or **Read and act**. A connection never has more access than your role. Agents can't take interviews, manage your team or billing, or delete candidates. Revoke a connection anytime in Paircraft under **Settings → Connected apps**.

## AI models and hiring decisions

Paircraft's own AI models, not your agent, write interview scores and the reviewer's answers. Paircraft runs these models through the providers listed in its [privacy policy](https://paircraft.ai/privacy/), depending on the workspace's model settings. Scores and reviewer answers are evidence for the hiring team. A person reviews the work and records each hiring decision, in Paircraft or by approving it in their AI app. Paircraft never advances or rejects a candidate on its own, and candidates are told before they start that the hiring team may use AI to evaluate their work.

## Privacy, support and security

Paircraft sends your AI app the data its tools request, such as candidate details, reviews and evidence. The app's provider handles it under its own terms. See the [privacy policy](https://paircraft.ai/privacy/) and [terms](https://paircraft.ai/terms/).

Support: [paircraft.ai/contact](https://paircraft.ai/contact/). To report a vulnerability, see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
