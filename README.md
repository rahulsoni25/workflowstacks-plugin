# WorkflowStacks

Search a free catalog of open-source AI skills, MCP servers and agent tools without leaving your AI assistant.

Describe a job, such as "transcribe meetings" or "track competitor prices", and the plugin finds matching open-source tools, shows their GitHub stars and explains what each one needs before you install it. It works with Claude, Cursor, Google Antigravity and any other app that supports remote MCP servers.

## What's inside

- **An MCP connection** to `https://workflowstacks.com/api/mcp` (Streamable HTTP).
- **One skill** that searches the catalog, compares matches and asks before it runs anything.

## Install

**Claude Code**

```
claude plugin marketplace add rahulsoni25/workflowstacks-plugin
claude plugin install workflowstacks@workflowstacks
```

For the connection only, without the skill:

```
claude mcp add --transport http workflowstacks https://workflowstacks.com/api/mcp
```

**Claude on the web, desktop or phone:** open Settings, then Connectors, choose **Add custom connector** and paste `https://workflowstacks.com/api/mcp`.

**Google Antigravity**

```
agy plugin install https://github.com/rahulsoni25/workflowstacks-plugin
```

**Cursor, VS Code and others:** add the address above as a remote MCP server.

## Tools

| Tool | What it does | Sign-in |
| :- | :- | :- |
| `search_skills` | Finds skills, MCP servers and agents for a task | No |
| `get_skill` | Returns the guide for one listing | No |
| `list_my_skills` | Lists what you saved | Yes |
| `install_skill` | Saves a listing to your library | Yes |
| `uninstall_skill` | Removes a saved listing | Yes |
| `subscribe_weekly_digest` | Emails you the Monday list, after you confirm by email | No |

Sign-in works in Claude today. In other apps, search and guides work without it.

## Try asking

- "Find an open-source tool that transcribes meetings."
- "Is there an MCP server for Google Sheets? Compare the top three."
- "What do people use to build n8n workflows with Claude?"

## What it sends and stores

The plugin sends your search words, or the name of the listing you open, to workflowstacks.com. Opening a guide adds one to that listing's install count. Saved listings are kept with your library. Your email address is sent only if you ask for the weekly digest. The plugin runs no code on your computer.

Listings link to third-party repositories, each under its own licence. Read the source before you give any tool access to private data.

- Privacy: https://workflowstacks.com/privacy
- Help: https://workflowstacks.com/help or rahul@workflowstacks.com

## Licence

MIT for the files in this repository. WorkflowStacks is made by [FluoDigital](https://fluodigital.com) in Dubai.
