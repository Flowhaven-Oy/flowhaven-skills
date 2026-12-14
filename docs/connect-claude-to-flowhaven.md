# Connect Claude to your Flowhaven org

Connect your Flowhaven Salesforce sandbox or production org to Claude, and Claude can read your licensing data and answer questions about it: agreements, minimum guarantees, granted rights, submissions and royalty reports. The flowhaven-insights skill is read-only. It does not create or change records.

Salesforce now connects AI tools such as Claude as **registered agents** in its **Headless Toolkit app**. You register Claude once per org, and Salesforce sets up the sign-in app for you. Setup takes about 20 minutes of clicking, plus some waiting while Salesforce activates it.

> **Set up before December 2026?** If you connected through an External Client App you created by hand, it keeps working until **8 December 2027**. Register Claude as an agent (Steps 1 to 3) before then, then update the connector in Claude (Step 5). See [Moving from an External Client App](#moving-from-an-external-client-app).

## Before you start

| You need | Why |
|---|---|
| A Salesforce admin for your Flowhaven org | to prepare the org, turn on the MCP server and register Claude |
| **Usage-based billing (Flex Credits)** in production | Salesforce only lets you register an agent in production when it is on. The no-cost Salesforce Foundations SKU includes Flex Credits. Sandboxes don't need it to try the setup |
| A Claude plan with custom connectors (Pro, Max, Team or Enterprise) | to add the connector. Team or Enterprise is recommended so admins control access and retention |
| A Claude **Owner**, on Team and Enterprise plans | Owners add the connector once for everyone; members then just click Connect |
| Your Flowhaven org's **My Domain**, and whether it's a **sandbox or production** | both go into the connector URL in Step 4 |
| A read-only permission set for the people who will use Claude, with **API Enabled** | Claude only sees what each person's user can see |

**Connect each person as themselves with a read-only permission set.** Do not share one login between people, and do not connect as an administrator. See [admin guardrails](admin-guardrails.md) for the recommended setup.

Start with your **Flowhaven sandbox**. Move to production once your team trusts the answers.

**About cost.** Salesforce counts every request a registered agent makes in production as an **Agent Action**. Each org gets a monthly allowance per user, and after that Agent Actions use Flex Credits. Sandboxes aren't metered. Ask your Salesforce account team what applies to your contract.

## Step 1: Prepare your Flowhaven org

Do this **in the org you want to connect**. A registration in your sandbox only works for that sandbox, and one in production only works for production.

1. **Flex Credits (production).** From the App Launcher open **Digital Wallet** and look for the **Flex Credits** consumption card. If it isn't there, talk to your Salesforce account team, or ask about the Salesforce Foundations SKU.
2. **Data 360.** In Setup, Quick Find **Data Cloud Setup** and check that it is on. Salesforce turns it on for most orgs. In sandboxes and orgs without automatic provisioning, click **Get Started** (you need the System Administrator profile and the Data Cloud Architect permission set).
3. **Permission to register agents.** In Setup, Quick Find **Permission Sets**, open **Manage Headless Toolkit**, click **Manage Assignments** and add the admins who will register Claude. Nobody has it by default.

## Step 2: Turn on the MCP server

1. In Setup, Quick Find **MCP Servers**, select **MCP Servers** under API Catalog and open the **Salesforce Servers** tab.
2. Turn on **SObject All** (`platform/sobject-all`). Claude uses it to read records. It can take up to 2 minutes to become active.
3. Leave the other servers off. This version of the skill does not use them.

If there is no **Salesforce Servers** tab, your org is missing a backend permission that only Salesforce can switch on. Ask Salesforce Support to enable `MCPService_Permission`.

## Step 3: Register Claude as an agent

Before you start, decide which permission set may use Claude: normally the read-only permission set from [admin guardrails](admin-guardrails.md). Registration only lets you pick a permission set that already exists.

1. From the App Launcher, open the **Headless Toolkit** app.
2. Go to **Secure, Agent Identity** and click **Register an Agent**.
3. **Name:** name it for its job, for example `Claude for Flowhaven Insights`.
4. **Managed By:** the person accountable for this agent long term, such as the licensing operations lead.
5. **Where the agent runs:** **On a provider's server**. Claude's connectors run on Anthropic's servers.
6. **How users sign in:** **With Salesforce (OAuth)**. In **Redirect URL** enter exactly `https://claude.ai/api/mcp/auth_callback`
7. **Permission set:** select the read-only permission set. Only people with it can use Claude in this org.
8. **Scope:** always assign one. Choose **Create a new scope**, name it `Flowhaven read-only`, keep **Block most data access by default**, and add only the Flowhaven objects your team asks Claude about. A scope can only narrow what each user can already see.
9. Save, then copy the agent's **consumer key** from its registration. If Salesforce also shows a **client secret**, copy that too.

The consumer key identifies Claude in your org, and a client secret is a secret. Paste them only into Claude's connector settings (Step 5), never into a chat, email or ticket. Claude will never ask you for them in a chat.

## Step 4: Build the server URL for your Flowhaven org

Each connector needs a URL built from your Flowhaven org's **My Domain**. You'll find it under **Setup, My Domain**, or in your browser's address bar: it's the part before `.my.salesforce.com`. In a sandbox, add two hyphens and the sandbox name, such as `acme--uat`.

| Your Flowhaven org | My Domain looks like | Server URL |
|---|---|---|
| Production | `acme` | `https://api.salesforce.com/platform/mcp/v1/d/acme/platform/sobject-all` |
| Sandbox | `acme--uat` | `https://api.salesforce.com/platform/mcp/v1/d/acme--uat/sandbox/platform/sobject-all` |
| Developer Edition | `acme-dev-ed` on `.develop.my.salesforce.com` | `https://api.salesforce.com/platform/mcp/v1/d/acme-dev-ed/develop/platform/sobject-all` |

Replace `acme` with your own My Domain. Keep the `platform/` before `sobject-all`: without it the URL doesn't work.

Skip the shorter URL Salesforce shows on the MCP Servers page. It's the same for every org, so Claude can only hold one connector with it. Because every org gets its own URL, you can connect your Flowhaven sandbox and production side by side, each as its own connector, and the sign in goes straight to the right org.

## Step 5: Add the Flowhaven connector in Claude

On Team and Enterprise plans an **Owner** does this once for the whole organization. On Pro and Max you do it yourself. Add one connector for each Flowhaven org you want to use.

1. In Claude, open **Customize, Connectors** (Owners: **Organization settings, Connectors**), click **+** and choose **Add custom connector**.
2. Name it after the org, such as `Flowhaven Sandbox` or `Flowhaven Production`. With several orgs connected, the name is how you and Claude tell them apart.
3. Remote MCP server URL: the URL you built in Step 4.
4. Under the OAuth client settings, use your own OAuth client. **OAuth Client ID:** the consumer key from Step 3. **OAuth Client Secret:** the client secret if Step 3 gave you one, otherwise leave it empty.
5. Click **Add**.

## Step 6: Connect, sign in and test

1. Log out of other Salesforce orgs first, or use a private browser window, so a session from another org can't get in the way.
2. In **Customize, Connectors**, click **Connect** next to your Flowhaven connector.
3. On the Salesforce login page, click **Use Custom Domain**, enter your Flowhaven org's My Domain, and sign in with **your own read-only user** in that org. Then click **Allow**.
4. Back in Claude, the connector shows as connected. Click **Configure** and block the tools that create, update or delete records. The skill never uses them, and blocking them adds another lock.
5. Add the flowhaven-insights skill if you haven't yet. The repository README shows how: from the plugin marketplace, or by uploading the zip.
6. In a new chat, turn the connector on and ask:

> *Which Flowhaven org are you connected to? Tell me its name and whether it's a sandbox or production.*

Claude should answer with your org's name and type. Then try a read-only question, for example:

> *Which agreements expire in the next 90 days?*

> *Which licensees are behind on their minimum guarantee?*

> *Which submissions have been waiting for approval more than 10 days?*

## Moving from an External Client App

If you connected before Salesforce introduced agent registration, you created a `Claude MCP Client` External Client App with the `mcp_api` scope by hand. That app keeps working until **8 December 2027**, when Salesforce stops accepting it. To move:

1. Do Steps 1 to 3 in the same org.
2. In Claude, edit the Flowhaven connector: replace the OAuth Client ID with the registered agent's consumer key (and add its client secret, if any). The server URL stays the same.
3. Everyone disconnects and connects again (Step 6).
4. Once everyone is on the new connection, disable the old External Client App in Setup.

## How to disconnect

- **One person:** in Claude, open **Customize, Connectors**, open the Flowhaven connector and click **Disconnect**.
- **Remove the connector for everyone:** a Claude Owner opens **Organization settings, Connectors** and removes it.
- **Cut access from the Salesforce side:** in the Headless Toolkit app, open **Agent Identity** and deactivate or remove the Claude agent, or remove the permission set from a person. This ends Claude's access to that org.

See [admin guardrails](admin-guardrails.md) for checking access afterwards.

## Troubleshooting

| What you see | Likely cause | Fix |
|---|---|---|
| No **Access Salesforce hosted MCP servers** (`mcp_api`) scope when creating an External Client App | Salesforce no longer lets you create one by hand for MCP | register Claude in the Headless Toolkit app (Step 3) |
| No **Headless Toolkit** app in the App Launcher | you don't have the Manage Headless Toolkit permission set, or the org isn't prepared | Step 1; in production check Flex Credits |
| You can't register an agent in production | usage-based billing (Flex Credits) is off | talk to your Salesforce account team; try the setup in a sandbox meanwhile |
| No **Salesforce Servers** tab under MCP Servers | missing backend permission | ask Salesforce Support to enable `MCPService_Permission` |
| `invalid_client_id` on the Salesforce login page | the registration is still activating, or you signed in to a different org | wait a few minutes and retry in a private window with **Use Custom Domain** |
| "A connector with this URL already exists" | another connector already uses that URL | build the org-specific URL in Step 4 |
| `OAUTH_APPROVAL_ERROR_GENERIC` | URL not in the Step 4 format, or an open session in another org | check the URL and retry in a private window |
| Login page complains about the redirect | Redirect URL typo in the registration | must be exactly `https://claude.ai/api/mcp/auth_callback` |
| You can't authorize Claude | you don't have the permission set chosen at registration | ask your Salesforce admin |
| Sign in works but every request fails | SObject All is off, or your user lacks API Enabled | fix it, then disconnect and connect again |
| You can't add a custom connector | your Claude role isn't Owner | ask a Claude Owner to add it (Step 5) |
| Claude says it can't read some records | your permission set or the agent's scope doesn't cover them | ask your Salesforce admin whether you should have access; Claude won't suggest changes |

## Sources

- Set Up Your Org, Salesforce Hosted MCP Servers: https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/setup-overview.html
- Prepare Your Org for the Headless Toolkit App: https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_org_prep.htm&type=5
- Quickstart: Register and Scope Your Third-Party Agent: https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_register_third_party_agents.htm&type=5
- Find Your Server URL: https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/server-urls.html
- Configure Claude, Salesforce Hosted MCP Servers: https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/claude.html
- Understand Agent Actions in Headless Use Cases: https://help.salesforce.com/s/articleView?id=005360285&type=1
