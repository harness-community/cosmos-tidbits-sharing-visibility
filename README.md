# Cosmos | Tidbits | Sharing & Visibility — Share Sessions, Experts, and Spaces

> **Bite-sized how-to** | ~15 min walkthrough

---

## What is Cosmos?

**Cosmos** is Augment Code's AI-native software factory platform. It runs specialized AI agents — called **Experts** — that read your repositories, execute tools, and automate engineering workflows such as authoring PRs, reviewing code, and triaging incidents. You interact with Experts through **Sessions**, and control who can see and use everything through **visibility settings**.

---

## What does this Tidbit demonstrate?

Sharing & Visibility in Cosmos — covering three layers:

1. **Spaces** — Scoped team contexts that group Experts, Environments, Sessions, and Secrets for a specific team or workstream.
2. **Expert visibility** — Private (just you) or Organization (everyone), plus a Share dialog to invite specific teammates. Control who can launch the agent.
3. **Session visibility** — Shared (org-wide) vs Private. Control who can see the conversation.

---

## Key Concepts

| Concept | What it is |
|---|---|
| **Session** | A conversation with an Expert — every message, agent turn, and tool call |
| **Expert** | A reusable agent configuration: system prompt, model, capabilities, environment, and visibility |
| **Shared** | Visible and accessible to everyone in your organization |
| **Private** | Only you can see it — shows a **Personal badge** next to the Expert name |
| **Space** | A scoped team context grouping Experts, Environments, Sessions, Secrets, and MCP servers |
| **Organization** | The top-level Cosmos account all teammates belong to |

---

## Prerequisites

> **New to Cosmos?** If you haven't used Cosmos before, start with the [Cosmos Onboarding Tidbit](https://github.com/harness-community/cosmos-onboard-tidbit) first. It walks you through creating your account, connecting a GitHub repository, and setting up your first software factory with Experts.

- A Cosmos account at [cosmos.augmentcode.com](https://cosmos.augmentcode.com)
- At least one Expert created (use Cosmos Advisor to create one if needed — New Session → Cosmos Advisor)
- One or more teammates in your organization (to demonstrate sharing with specific users)

---

## Step 1 — Set Up a Space

**What is a Space?** A Space is a scoped team context in Cosmos. It groups everything a team needs — Experts, Environments, Sessions, Secrets, and MCP servers — in one dedicated workspace. When you're in a Space, you only see the resources that belong to that team.

**Spaces** group the Experts, Environments, Sessions, Secrets, and MCP servers for a team or workstream. Most organizations create one Space per team — Engineering, DevOps, Data Science, etc.

**How to create a Space:**

1. Go to **Settings → Spaces** (under Organization in the left sidebar)
2. Click **Add a space** (top right)
3. Fill in the form:
   - **Name** (required) — e.g. "backend-team"
   - **Icon** — optional, choose an emoji or Lucide icon
   - **Space slug** — auto-generated from the name; edit before creating if needed. This **cannot be changed** after creation.
   - **Experts** — optional; you can add existing experts now or later
   - **Environments** — optional; you can add environments now or later
4. Click **Create Space**

**Switch to a Space:**

1. Click the **Cosmos** name/icon in the top left of the sidebar
2. A Space picker dropdown appears — select the Default space or any named Space
3. Only the resources (Experts, Sessions, Environments) belonging to that Space are shown

**What to know about Spaces:**
- Space assignment is **not** the same as access control — assigning a resource to a Space organizes it, it does not automatically grant access to Space members
- The **Default space** always exists and cannot be renamed or deleted
- Until you create a named Space, everything lives in the Default space
- Each Space has its own **Sharing** settings — found in the Space's settings page under the Sharing section

**How to share a Space:**

1. In the Space settings page, scroll to **Sharing** and open the Share dialog
2. Search for users, groups, or service accounts and set their access level
3. **General access → Organization access** is set to **None** by default — the Space is private unless you explicitly invite people
4. The **"Apply to the resources in this space"** checkbox lets you extend the same access to all Experts, Environments, Secrets, and MCP servers inside the Space — but only for resources you have permission to manage

> **Important:** Checking "Apply to resources" does not override individual resource permissions. Each Expert and Session still has its own access controls — Space sharing and resource sharing are independent.

> **Deleting a Space:** The Danger zone at the bottom of the Space settings page lets you permanently delete a Space. Referenced resources are moved to your selected reassignment target and are not lost.

---

## Step 2 — Create and Configure Expert Visibility

**What is an Expert?** An Expert is a reusable AI agent configuration — it defines the system prompt, model, tools, capabilities, and visibility setting. You create an Expert once and anyone with access can launch a Session from it anytime.

An Expert's visibility setting drives the default visibility of every Session started from it — so configure this before creating sessions.

**How to create an Expert:**

1. Go to **Settings → Experts** (under Agents in the left sidebar)
2. Click **Create an expert** (top right)
3. Choose your type:
   - **Custom Expert** — define the name, system prompt, model, and capabilities from scratch
   - **Template Expert** — pick from pre-built templates (Code Review, PR Author, Incident Response, etc.), select the ones you want, click Next, and Cosmos sets them up automatically
4. After creation, the Expert appears in the list with a visibility badge

Experts have two visibility settings:

| Setting | Who can use it |
|---|---|
| **Private** (Personal badge) | Only you — no label shown in the Experts list. Open the Expert to see the Personal badge next to its name. |
| **Organization** (Team badge) | Everyone in your organization — shows a "shared" label in the Experts list. Open the Expert to see the Team badge next to its name. |

**How to change an Expert's visibility:**

1. Go to **Settings → Experts**
2. Open the Expert you want to change
3. Find the **Sharing** / **Visibility** setting
4. Choose **Private** (while building/testing) or **Organization** (ready to share)

**Sharing with specific people (without making it org-wide):**

Keep the Expert set to Personal, then use the **Share expert** dialog in the Sharing section. You can add:

- **Users** — individual teammates by name or email
- **Groups** — a whole team group at once
- **Service accounts** — for automation and integrations

> **Note:** There is no Spaces option in the Share Expert dialog. Spaces only control where the Expert is organized — not who can access it. Sharing is managed separately via the Share expert dialog.

**Assigning an Expert to a Space:**

1. Scroll down to the **Spaces** section inside the Expert settings
2. Click the **Select a space** dropdown — all available Spaces are listed
3. Select the Space you want (e.g. nida-tidbit-demo) and click **Add**
4. The Expert now appears inside that Space when teammates switch to it

> **Tip:** Sessions started from an Organization-level Expert default to Shared, so the conversation is visible to the whole org by default.

---

## Step 3 — Understand Session Visibility

**What is a Session?** A Session is one running, stateful execution of an Expert — it has its own conversation history, workspace, file system, and tool calls. Every time you start a new conversation with an Expert, you're creating a new Session.

> **Prerequisites:** Before starting a Session, you need at least one Environment set up. Click **New Session** → open the environment dropdown → **Add Environments** to create one. The Default environment works fine for this walkthrough.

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
2. To open the Share dialog, use either of these two ways:
   - Click the **three dots (⋯)** next to the session name at the top → select **Share session**
   - Or open the **Details panel** using the icon in the top right → click **Share**
3. From the Share dialog:
   - Search and add users, groups, or service accounts
   - Grant them **Viewer** (read only), **Contributor** (read + use session credentials), or **Editor** (contribute + change settings) access
   - Copy a shareable link using the **Copy link** button
   - Revoke access from a teammate if needed

> **Security note:** Contributor and Editor access allow people to initiate actions using the session's credentials and integrations — even without direct access to those resources. Only grant these roles to people you trust.

> **Note:** Sharing with individual teammates is available to the session's owner.

---

## Step 4 — Share a Session with Specific Teammates

Even if a session is not shared org-wide, you can give individual teammates access:

1. Open the session
2. Click the **three dots (⋯)** next to the session name → **Share session**, or open the **Details panel** → **Share**
3. Search for the teammate by name or email
4. Grant **Viewer** (read only), **Contributor** (read + use session credentials), or **Editor** (contribute + change settings) access
5. Copy the link and send it — the teammate can open the session in their browser
6. To remove access, return to the Share dialog and revoke

---

## Resources

- [Cosmos Getting Started](https://docs.augmentcode.com/cosmos/getting-started)
- [Cosmos Experts](https://docs.augmentcode.com/cosmos/experts)
- [Sessions overview](https://docs.augmentcode.com/cosmos/sessions-overview)
- [Cosmos Spaces](https://docs.augmentcode.com/cosmos/spaces/overview)
