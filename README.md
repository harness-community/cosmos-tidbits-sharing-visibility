# Cosmos | Tidbits | Sharing & Visibility — Share Sessions, Experts, and Spaces

> **Bite-sized how-to** | ~15 min walkthrough

---

## What is Cosmos?

**Cosmos** is Augment Code's AI-native software factory platform. It runs specialized AI agents — called **Experts** — that read your repositories, execute tools, and automate engineering workflows such as authoring PRs, reviewing code, and triaging incidents. You interact with Experts through **Sessions**, and control who can see and use everything through **visibility settings**.

---

## What does this Tidbit demonstrate?

Sharing & Visibility in Cosmos — covering three layers:

1. **Session visibility** — Shared (org-wide) vs Private (lock badge). Control who can see the conversation.
2. **Expert visibility** — Private, specific teammates, Spaces, or the entire Organization. Control who can launch the agent.
3. **Spaces** — Scoped team contexts that group Experts, Environments, Sessions, and Secrets for a specific team or workstream.

---

## Key Concepts

| Concept | What it is |
|---|---|
| **Session** | A conversation with an Expert — every message, agent turn, and tool call |
| **Expert** | A reusable agent configuration: system prompt, model, capabilities, environment, and visibility |
| **Shared** | Visible and accessible to everyone in your organization |
| **Private** | Only you can see it — shows a lock badge |
| **Space** | A scoped team context grouping Experts, Environments, Sessions, Secrets, and MCP servers |
| **Organization** | The top-level Cosmos account all teammates belong to |

---

## Prerequisites

> **New to Cosmos?** If you haven't used Cosmos before, start with the [Cosmos Onboarding Tidbit](https://github.com/harness-community/cosmos-onboard-tidbit) first. It walks you through creating your account, connecting a GitHub repository, and setting up your first software factory with Experts.

- A Cosmos account at [cosmos.augmentcode.com](https://cosmos.augmentcode.com)
- At least one Expert created (use Cosmos Advisor to create one if needed — New Session → Cosmos Advisor)
- One or more teammates in your organization (to demonstrate sharing with specific users)

---

## Step 1 — Understand Session Visibility

Sessions in Cosmos have two visibility states:

**Shared** — visible and accessible to everyone in your organization.
**Private** — only you can open it. Private sessions show a lock badge in the sidebar.

**What determines the default?**

The default visibility of a new session is set by the Expert it was started from:
- Sessions started from an Expert shared with the organization → default **Shared**
- Sessions started from a personal (Private) Expert → default **Private**
- Sessions started by a trigger or automation → default **Shared**

**How to check and change a session's visibility:**

1. Open any session
2. Look at the session header — a lock badge means Private
3. Click **Share** in the session header to open the Share dialog
4. From the Share dialog:
   - Search for a teammate and grant them **Viewer** access
   - Copy a shareable link to the session
   - Revoke access from a teammate if needed

> **Note:** Sharing with individual teammates is available to the session's owner.

---

## Step 2 — Configure Expert Visibility

You have full control over who can launch your Expert. The four levels are:

| Level | Who can use it |
|---|---|
| **Private** | Only you |
| **Specific teammates** | Named teammates you invite |
| **Spaces** | Members of a specific Space |
| **Organization** | Everyone in your organization |

**How to change an Expert's visibility:**

1. Go to **Settings → Experts**
2. Open the Expert you want to change
3. Find the **Sharing** / **Visibility** setting
4. Select the level that fits your use case:
   - **Private** — experimental or personal Experts you're still building
   - **Specific teammates** — Experts you want to share with a few people before a wider rollout
   - **Spaces** — team-specific Experts (a backend team's PR Reviewer, a data team's Query Expert)
   - **Organization** — shared Experts everyone in the org can launch

> **Tip:** Sessions started from an Organization-level Expert default to Shared, so the conversation is visible to the whole org by default.

---

## Step 3 — Share a Session with Specific Teammates

Even if a session is not shared org-wide, you can give individual teammates viewer access:

1. Open the session
2. Click **Share** in the session header
3. Search for the teammate by name or email
4. Grant **Viewer** access
5. Copy the link and send it — the teammate can open the session in their browser
6. To remove access, return to the Share dialog and revoke

---

## Step 4 — Work with Spaces

**Spaces** group the Experts, Environments, Sessions, Secrets, and MCP servers for a team or workstream. Most organizations create one Space per team — Engineering, DevOps, Data Science, etc.

**Switch to a Space:**
1. Click the **Cosmos** button in the sidebar
2. Select the Default space or any named Space
3. Only the sessions, experts, environments, and secrets belonging to that Space are shown

**What to know about Spaces:**
- Space membership is **not** an access grant — resource-level access controls still apply
- Resources configured for all Spaces (org-wide) can appear across teams, subject to their own access
- The **Default space** always exists and cannot be renamed or deleted
- Until you create a named Space, everything lives in the Default space

**When to create a Space:**
- More than one team shares the same Cosmos organization
- You want to keep team Experts and sessions separate from other teams
- You want team-specific secrets and MCP server configurations

---

## Resources

- [Cosmos Getting Started](https://docs.augmentcode.com/cosmos/getting-started)
- [Cosmos Experts](https://docs.augmentcode.com/cosmos/experts)
- [Sessions overview](https://docs.augmentcode.com/cosmos/sessions-overview)
- [Cosmos Spaces](https://docs.augmentcode.com/cosmos/spaces/overview)
