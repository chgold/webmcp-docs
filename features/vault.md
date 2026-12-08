---
title: Site Vault
description: Managing your site connections in the Goldnat vault — adding sites, token encryption, OAuth, and token lifecycle.
---

# Site Vault

The Vault is where all your site connections are stored. Every token, credential, and OAuth grant is encrypted at rest using AES-256-GCM. The Vault page lets you add, update, and remove sites, and shows the status of each connection.

## Adding a Site

### Quick Connect

1. Go to **Sites** in the sidebar.
2. Click **Add Site**.
3. Enter the **Site URL** (e.g., `https://community.example.com`).
4. Choose the platform if not auto-detected (WordPress, XenForo, Drupal, Custom).
5. Paste your **API Token**.
6. Click **Add**.

The platform will attempt to fetch the site's Servio manifest to discover available tools. If the manifest is found, tool details are filled in automatically.

### Prompt Token Detection

Some sites generate a combined prompt containing the token, refresh token, and site URL. If you paste such a prompt into the token field, the system detects the format and parses all fields automatically. You will see a confirmation message: "Full prompt detected — refresh token and URL will be saved automatically."

### OAuth Connection

For sites registered in the Directory with OAuth support:

1. Click **Connect** on the site card in the Directory.
2. You are redirected to the site's login page.
3. After authenticating, the authorization code is exchanged for an access token.
4. The token and refresh token are stored encrypted in the vault.

## How Tokens Are Stored

All tokens are encrypted before being written to the database:

- **Algorithm**: AES-256-GCM
- **Key**: Derived from the `ENCRYPTION_KEY` environment variable (64 hex characters)
- **Per-token IV**: Each token gets a unique initialization vector
- **Decryption**: Happens only at the moment of a tool call — decrypted values are never cached

This means even if the database is compromised, tokens remain unreadable without the encryption key.

## Token Statuses

| Status | Meaning |
|--------|---------|
| **Active** | Token is valid and ready for use |
| **Expired** | Token has passed its expiry date; update required |

The vault page shows the status badge next to each site. Expired tokens need to be updated manually (for Bearer tokens) or will be refreshed automatically (for OAuth tokens with a valid refresh token).

## Approving Sensitive Actions

Some actions cannot be undone or involve money, such as deleting a post, refunding an order or cancelling a subscription. The site does not run them when the AI asks. It holds the action and asks you first.

- **On sites that support approval in the chat**, a card appears in the conversation with **Approve** and **Decline**. Choose **Remember my approval** to let the same action, or all actions of that kind on this site, run without asking for a while: **for 1 hour**, **for today**, **for this conversation** or **until I cancel it**. The site decides which of these it offers, and some actions involving money can only be remembered one at a time.
- **On other sites**, the card links to the site, where you confirm while signed in.

While one action waits for your decision, the AI does not send further changes to the same site. If you approve and choose to remember, the waiting changes can run under the same permission.

### Remembered Permissions

Open **Remembered permissions** (the shield button on a site's row) to see what this site lets goldnat run without asking, to cancel a permission, or to allow a new one. Allowing a new one opens the site in a new tab, where you approve while signed in. Permissions for a conversation end when the conversation is deleted, and the site ends them after 24 hours at most.

The site still checks your own permissions on every call. A remembered permission never lets the AI do more than you can do yourself.

## Editing and Deleting

### Update Token

1. Click on the site entry.
2. Click **Update Token**.
3. Paste the new token value.
4. Click **Save**.

The old token is overwritten — there is no version history for tokens.

### Delete Site

1. Click the delete icon on the site entry.
2. Confirm the deletion.

::: warning
Deleting a site removes it from all groups, active sessions, and agent configurations. Conversation history referencing the site is preserved but tools from the site will no longer be callable.
:::

## Vault Sections

The Vault page is organized into two sections:

### Your Sites
Sites you connected manually by pasting API tokens. These are personal to your account.

### Servio Site Tokens
Tokens generated automatically through the Servio OAuth flow. These appear when you connect via the Directory using OAuth.

## Username Detection

When adding a site, you can optionally specify your username on that site. If left empty, the platform will attempt to detect it automatically by calling a user-info tool (if available). Knowing the username helps the AI personalize interactions and filter results.

## Vault Limits by Tier

| Plan | Max Sites in Vault |
|------|-------------------|
| Free | 2 |
| Pro | 10 |
| Harness | 100 |
| Team | Unlimited |
