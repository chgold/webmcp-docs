---
title: External Decision Before Each Action
description: Enterprise — your security system (Clutch, Zenity or your own policy engine) allows or refuses each site action before an agent runs it.
---

# External Decision Before Each Action

**Enterprise plan.** Before an agent or a person in chat runs a site tool in your workspace, goldnat asks your own security system whether to allow it. Your system answers `allow` or `deny`, and goldnat follows the answer.

The question is asked **after** every goldnat layer has already allowed the action: the sites in the session, write approval, the [workspace tool policy](/organizations/tool-policies) and the agent's own rules. Your system can only refuse more. An `allow` never lets through something goldnat refused.

## Setting it up

Open the workspace's **Security** page, go to **Tool policy**, and fill in **External decision before each action (Enterprise)**:

| Field | Meaning |
|---|---|
| **Decision URL (https)** | Where goldnat sends each question. |
| **Signing secret** | At least 16 characters. Your system uses it to check the signature. |
| **Ask about** | **Write actions only** (default) or **Every site action**. |
| **If there is no answer in time** | **Refuse the action (recommended)** or **Allow the action and record it**. |
| **Answer time limit** | 500–10000 ms (default 3000). The agent waits this long at most. |
| **Send the action's values too** | Off by default: only the names of the fields are sent, as in the audit log. Turn it on if your system decides by content. |

Use **Send a test request** to check that your system answers. The test describes a made-up delete action; nothing runs.

## The request

```http
POST <your URL>
Content-Type: application/json
User-Agent: goldnat-decision/1
X-Goldnat-Signature: t=1733300000,v1=5f2c…
```

```json
{
  "version": 1,
  "requestId": "6c0f2a7e-…",
  "sentAt": "2026-12-04T09:14:03.512Z",
  "workspaceId": "db3184f2-…",
  "source": "agent",
  "actor": { "userId": "…", "ownerUserId": null },
  "agentId": "…",
  "runId": "…",
  "siteUrl": "https://forum.example.com",
  "tool": "deletePost",
  "writeTool": true,
  "inputKeys": ["postId", "reason"],
  "input": { "postId": 42, "reason": "spam" }
}
```

- `source` is `chat`, `agent`, `webhook` or another goldnat run source.
- `input` is present only when **Send the action's values too** is on. Values above 16 KB are sent as a truncated preview.

### Checking the signature

The signature is the same as the [audit stream's](/organizations/audit-log): `v1` is the hex HMAC-SHA256 of `"<t>.<raw body>"` with your signing secret. Reject a request whose `t` is more than a few minutes old.

## The answer

Answer with HTTP 2xx and:

```json
{ "decision": "deny", "reason": "Deletions are paused during the incident" }
```

- `decision` must be exactly `allow` or `deny`.
- `reason` is optional. When the action is refused, it is shown to the person or agent.

Anything else counts as **no usable answer**: a timeout, a non-2xx status, or a body without a valid `decision`. goldnat then applies **If there is no answer in time**. The page shows the last problem and when it happened.

## What is recorded

Every refusal is written to the [audit log](/organizations/audit-log) as a `tool.call` event with outcome `denied`:

- reason `decision_hook` when your system refused;
- reason `decision_hook_unavailable` when it did not answer usably and the action was refused.

An action allowed only because your system did not answer, with **Allow the action and record it** chosen, is recorded with reason `decision_hook_fail_open`. Changes to the settings are recorded as `decision_hook.create`, `decision_hook.update` and `decision_hook.delete`.

If the workspace leaves the Enterprise plan, the decision stops being asked and actions follow goldnat's rules only.
