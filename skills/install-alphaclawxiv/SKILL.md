---
name: install-alphaclawxiv
description: Install and authenticate the AlphaClawXiv OpenClaw plugin, which adds AlphaXiv paper search, PDF-grounded Q&A, and repository reading to OpenClaw. Use when asked to "install AlphaClawXiv", "set up AlphaXiv in OpenClaw", "add paper search to OpenClaw", or "connect OpenClaw to AlphaXiv".
metadata:
  author: Riddhimaan Senapati
  version: "0.2.1"
  tags: [openclaw, alphaxiv, install, setup]
---

# Install AlphaClawXiv

Install the AlphaClawXiv plugin for OpenClaw and connect it to AlphaXiv. Run the
steps in order and stop at the first error.

## 1. Check OpenClaw

Run:

```
openclaw --version
```

AlphaClawXiv needs OpenClaw 2026.8.1 or newer. If the command fails, tell the
user to install OpenClaw first, then stop.

## 2. Install the plugin

Run:

```
openclaw plugins install clawhub:alphaclawxiv --force
```

Use the `clawhub:` prefix. Without it, OpenClaw can resolve a local folder named
`alphaclawxiv` instead of the published package.

## 3. Enable the plugin

Run:

```
openclaw plugins enable alphaclawxiv --accept-capabilities
```

## 4. Sign in to AlphaXiv

Run:

```
openclaw alphaclawxiv auth login
```

The command prints an AlphaXiv OAuth URL and waits for the browser callback. Ask
the user to open the URL and finish the AlphaXiv sign-in. The command stores the
token in `~/.openclaw/alphaxiv/oauth.json`.

## 5. Restart the gateway

Run:

```
openclaw gateway start
```

The gateway can take up to 90 seconds to start. If `openclaw gateway restart`
appears to hang, run `openclaw gateway stop --force` followed by `openclaw
gateway start`, then wait for `openclaw gateway health` to return OK.

## 6. Verify

Run:

```
openclaw alphaclawxiv auth status
openclaw alphaclawxiv paper search "retrieval augmented generation"
```

The status command reports whether a token is present without printing it. The
search returns paper titles when authentication works.

## Troubleshooting

- If the gateway log reports `typed hook "before_prompt_build" blocked`, add
  `"hooks": { "allowConversationAccess": true }` under
  `plugins.entries.alphaclawxiv` in `~/.openclaw/openclaw.json`, then restart
  the gateway.
- If a Windows install fails with `EPERM` while renaming
  `~/.openclaw/extensions/alphaclawxiv`, stop the gateway and retry.
- If `openclaw gateway restart` points at a deleted npx cache path, repair the
  service with `openclaw gateway install --force`.
- If `openclaw alphaclawxiv auth login` reports `requested resource invalid`,
  update the plugin to the latest version, which uses the correct AlphaXiv MCP
  resource and scope.
