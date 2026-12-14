# Connect Claude to your Flowhaven org

Connect your Flowhaven Salesforce sandbox or production org to Claude, and Claude can read your licensing data and answer questions about it: agreements, minimum guarantees, granted rights, submissions and royalty reports. The flowhaven-insights skill is read-only. It does not create or change records.

Salesforce now connects AI tools such as Claude as **registered agents** in its **Headless Toolkit app**. You register Claude once per org, and Salesforce sets up the sign-in app for you. Setup takes about 20 minutes of clicking.

> **Set up before December 2026?** If you connected through an External Client App you created by hand, it keeps working until **8 December 2027**. See [Moving from an External Client App](#moving-from-an-external-client-app).

## Before you start

| You need | Why |
|---|---|
| A Salesforce admin for your Flowhaven org | to prepare the org, turn on the MCP server and register Claude |
| An org with the Headless Toolkit | Enterprise, Unlimited and Performance orgs and their sandboxes have it. Developer Edition orgs don't |
| A Claude plan with custom connectors (Pro, Max, Team or Enterprise) | to add the connector. Team or Enterprise is recommended so admins control access and retention |
| A Claude **Owner**, on Team and Enterprise plans | Owners add the connector once for everyone; members then just click Connect |
| A read-only Salesforce user for each person who will use Claude, with **API Enabled** | Claude only sees what each person's user can see |

**Connect each person as themselves with a read-only user.** Do not share one login between people, and do not connect as an administrator. See [admin guardrails](admin-guardrails.md) for the recommended setup.

Start with your **Flowhaven sandbox**. Move to production once your team trusts the answers.

**About cost.** Salesforce counts every request a registered agent makes in production as an **Agent Action**. Each org gets a monthly allowance per user, and after that Agent Actions use Flex Credits. Sandboxes aren't metered. Salesforce may ask for usage-based billing (Flex Credits) before it lets you register an agent in production. Ask your Salesforce account team what applies to your contract.

## Step 1: Give yourself access to the Headless Toolkit

Do every step **in the org you want to connect**. A registration in your sandbox only works for that sandbox, and one in production only works for production.

1. In Setup, Quick Find **Permission Sets** and open **Manage Headless Toolkit**.
2. Click **Manage Assignments**, then **Add Assignment**, tick the admins who will register Claude, click **Next** and **Assign**. Nobody has it by default.

## Step 2: Turn on the read-only MCP server

1. In Setup, Quick Find **MCP Servers** and open the **Salesforce Servers** tab.
2. Click **SObject Reads** and then **Activate**. It searches and reads records and has no tools that create, change or delete them. It can take up to 2 minutes to become active.
3. On the same page, under **Authentication Details**, copy the **Server URL**. You need it in Step 5. It looks like `https://api.salesforce.com/platform/mcp/v1/d/acme/platform/sobject-reads`.

Leave the other servers off. If there is no **Salesforce Servers** tab, ask Salesforce Support to enable `MCPService_Permission`.

## Step 3: Create a permission set for Claude users

Salesforce lets only people with the permission set you pick at registration use the agent. Without one, any user can authorise it.

1. In Setup, open **Permission Sets**, click **New**, name it `Claude Flowhaven Insights Users` and save. It needs no permissions of its own: it only says who may use Claude.
2. Click **Manage Assignments** and add the people who will use Claude.

## Step 4: Register Claude as an agent

1. From the App Launcher, open **Headless Toolkit** and click **Start Registration** under **Register an agent**.
2. **Agent Name:** `Claude for Flowhaven Insights`. **Managed By:** the person accountable for it. **Where does the agent run:** **On a provider's server** (Salesforce's own example is Claude.ai). Click **Next**.
3. **How do users authenticate:** **With Salesforce (OAuth)**. **Redirect URL:** exactly `https://claude.ai/api/mcp/auth_callback`. Click **Next**.
4. **Permission Set:** pick `Claude Flowhaven Insights Users`. Click **Next**.
5. **Scope:** keep **Create a new scope** and click **Register & Create Scope**.
6. Name the scope `Flowhaven read-only`, click **Next**, keep **Block most data access by default** and click **Next**.
7. On the exceptions page:
   - in the **Base access** row, click **Read** so it says **Allowed**. Create, Edit and Delete stay **Blocked**;
   - under **Exceptions**, click **Remove** on **Account** and **Contact**. Salesforce adds them with create and edit allowed. Once removed, they follow the base row, so Claude can still read licensees and contacts but can't change them.
8. Click **Next**, check the summary says Read allowed and everything else blocked, and click **Create & Apply**.

The agent page now shows **Scoped Access: Flowhaven read-only**. Two values from it go into Claude:

- **Agent ID** at the top of the page. This is Claude's OAuth Client ID.
- **Client secret:** on the **Overview** tab, next to **Consumer Key & Secret**, click **View in Setup**.

The client secret is a secret. Paste it only into Claude's connector settings (Step 5), never into a chat, email or ticket. Claude will never ask you for it in a chat.

## Step 5: Add the Flowhaven connector in Claude

On Team and Enterprise plans an **Owner** does this once for the whole organisation. On Pro and Max you do it yourself. Add one connector for each Flowhaven org you want to use.

1. In Claude, open **Customize, Connectors** (Owners: **Organization settings, Connectors**), click **+** and choose **Add custom connector**.
2. **Name:** after the org, such as `Flowhaven Sandbox` or `Flowhaven Production`. With several orgs connected, the name is how you and Claude tell them apart.
3. **Remote MCP server URL:** the Server URL from Step 2.
4. **OAuth Client ID:** the Agent ID. **OAuth Client Secret:** the client secret.
5. Click **Add**.

If you ever need to type the URL yourself, it follows this pattern. Replace `acme` with your My Domain (Setup, My Domain, the part before `.my.salesforce.com`):

| Your Flowhaven org | My Domain looks like | Server URL |
|---|---|---|
| Production | `acme` | `https://api.salesforce.com/platform/mcp/v1/d/acme/platform/sobject-reads` |
| Sandbox | `acme--uat` | `https://api.salesforce.com/platform/mcp/v1/d/acme--uat/sandbox/platform/sobject-reads` |

## Step 6: Connect, sign in and test

1. Log out of other Salesforce orgs first, or use a private browser window, so a session from another org can't get in the way.
2. In **Customize, Connectors**, click **Connect** next to your Flowhaven connector.
3. On the Salesforce login page, click **Use Custom Domain**, enter your Flowhaven org's My Domain, sign in with **your own read-only user** and click **Allow**. The connection is only made once you click Allow.
4. Back in Claude, check the connector shows as connected and is switched on for chats.
5. Add the flowhaven-insights skill if you haven't yet. The repository README shows how: from the plugin marketplace, or by uploading the zip.
6. In a new chat, ask:

> *Which Flowhaven org are you connected to? Tell me its name and whether it's a sandbox or production.*

Claude should answer with your org's name and type. Then try a read-only question, for example:

> *Which agreements expire in the next 90 days?*

> *Which licensees are behind on their minimum guarantee?*

## Moving from an External Client App

If you connected before Salesforce introduced agent registration, you created a `Claude MCP Client` External Client App with the `mcp_api` scope by hand, and used the **SObject All** server. That keeps working until **8 December 2027**, when Salesforce stops accepting it. To move:

1. Do Steps 1 to 4 in the same org.
2. In Claude, edit the Flowhaven connector: set the URL to the **SObject Reads** server URL, the OAuth Client ID to the Agent ID and the secret to the agent's client secret.
3. Everyone disconnects and connects again (Step 6).
4. Once everyone is on the new connection, disable the old External Client App in Setup, and deactivate SObject All if nothing else uses it.

## How to disconnect

- **One person:** in Claude, open **Customize, Connectors**, open the Flowhaven connector and click **Disconnect**.
- **Remove the connector for everyone:** a Claude Owner opens **Organization settings, Connectors** and removes it.
- **Cut access from the Salesforce side:** in the Headless Toolkit app, open the Claude agent and click **Deactivate** or **Deregister Agent**, or remove the permission set from a person.

See [admin guardrails](admin-guardrails.md) for checking access afterwards.

## Troubleshooting

| What you see | Likely cause | Fix |
|---|---|---|
| No **Access Salesforce hosted MCP servers** (`mcp_api`) scope when creating an External Client App | Salesforce no longer lets you create one by hand for MCP | register Claude in the Headless Toolkit (Step 4) |
| No **Headless Toolkit** in the App Launcher | you don't have the Manage Headless Toolkit permission set, or the org is a Developer Edition | Step 1; use a sandbox or production org |
| You can't register an agent in production | usage-based billing (Flex Credits) is off | talk to your Salesforce account team; try the setup in a sandbox meanwhile |
| No **Salesforce Servers** tab under MCP Servers | missing backend permission | ask Salesforce Support to enable `MCPService_Permission` |
| Your new permission set isn't in the registration list | the list loaded before you created it | click **Back** and **Next** to reload it |
| Claude doesn't use the new connector, or doesn't list it | Connect wasn't finished with **Allow**, or the connector is off for chats | click Connect again and finish the sign in; check the toggle under Customize, Connectors |
| `invalid_client_id` on the Salesforce login page | the registration is still activating, or you signed in to a different org | wait a few minutes and retry in a private window with **Use Custom Domain** |
| Login page complains about the redirect | Redirect URL typo in the registration | must be exactly `https://claude.ai/api/mcp/auth_callback` |
| You can't authorise Claude | you don't have the permission set chosen at registration | ask your Salesforce admin |
| Sign in works but every request fails | SObject Reads is off, or your user lacks API Enabled | fix it, then disconnect and connect again |
| You can't add a custom connector | your Claude role isn't Owner | ask a Claude Owner to add it (Step 5) |
| Claude says it can't read some records | your user can't see them | ask your Salesforce admin whether you should have access; Claude won't suggest changes |

## Sources

- Set Up Your Org, Salesforce Hosted MCP Servers: https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/setup-overview.html
- Prepare Your Org for the Headless Toolkit App: https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_org_prep.htm&type=5
- Quickstart: Register and Scope Your Third-Party Agent: https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_register_third_party_agents.htm&type=5
- Configure Claude, Salesforce Hosted MCP Servers: https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/claude.html
- Understand Agent Actions in Headless Use Cases: https://help.salesforce.com/s/articleView?id=005360285&type=1
