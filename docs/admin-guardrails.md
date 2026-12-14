# Admin guardrails

The flowhaven-insights skill is read-only by design, but the skill is the second lock. The first and real lock is what the connected Salesforce user is allowed to do. Set that up carefully.

## 1. Use a least privilege, read-only permission set

Create a permission set for Claude users with:

- **Read** on the Flowhaven objects in scope (agreements, minimum guarantees and installments, granted rights and their children, submissions and SKUs, royalty reports and lines, accounts).
- **Access that matches the person's user license level.** Each person sees through Claude what their own license level and role already let them see in Flowhaven. Add View All only where that level already covers every record; otherwise leave it off and let your sharing rules decide.
- **No Create, Edit or Delete** on any object.
- **API Enabled.**
- No Modify All Data, no View Setup and Configuration, no Customize Application, no Author Apex.

Assign it alongside a minimal profile. Test it in a sandbox first by signing in as that user and confirming that edit buttons are missing.

## 2. No admin or shared logins

- Do not connect Claude as a System Administrator or any user with Modify All Data. The skill will warn if it detects one.
- Do not share one Salesforce login between people. Each person connects as themselves, so Salesforce sharing, field security and audit logs apply to the right person.

## 3. Hide sensitive fields with field-level security

Remove read access, in the Claude permission set, to fields that the people using Claude do not need, such as:

- bank and payment details on accounts or invoices
- tax identifiers
- personal contact details and home addresses
- any free text fields that may hold personal data

Claude cannot read a field the user cannot read.

## 4. Per-user sign in

Every person signs in to Salesforce through the connector with their own user. Sign in goes through Salesforce's own login page, so no Salesforce password is stored in Claude. Claude connects as an agent registered in Salesforce's Headless Toolkit app. Treat the registered agent's client secret like a password: only an admin should handle them, and only in Claude's connector settings.

## 5. Lock down the connector in Claude

- Activate only the **SObject Reads** MCP server (`platform/sobject-reads`) in Salesforce. It has no tools that create, change or delete records. Leave the other servers off.
- When you register Claude in the Headless Toolkit app, always pick a permission set: without one, any user can authorise the agent. Assign a scope with Read allowed and Create, Edit and Delete blocked, and remove the Account and Contact exceptions Salesforce adds by default. Removing them keeps read access to licensees and contacts through the base row and takes away create and edit.
- On Team and Enterprise plans, only Owners add connectors. Decide who in your Claude organization may use the Flowhaven connector.

## 6. Know how to switch it off

- **Remove the agent:** in the Headless Toolkit app, open **Agent Identity** and remove Claude's registration to cut off everyone at once. If you still use an older hand-made External Client App, disable or delete it in Setup.
- **Remove the connector:** a Claude Owner removes it under **Organization settings, Connectors**. Individuals can disconnect under **Customize, Connectors**.
- **Remove the permission set** from anyone who should no longer have access.

## 7. Check what happened

- **Setup Audit Trail:** confirm that no configuration changes were made through the Claude user.
- **Login History:** review sign ins by Claude users and the app used.
- **Agent Tracing (Beta):** in the Headless Toolkit app, review what the registered Claude agent did. Turn it on under **Agent Observability (Beta)** in Setup.
- Field history and record history: with a read-only user these should show no changes by that user. Any change is a sign the permission set is wrong.

## 8. Sandbox first

Start in a full or partial copy sandbox. Move to production only after your team has checked the answers against Flowhaven reports and trusts them.

## 9. Check your own policies before connecting production data

- **Your AI and data policy:** confirm that using Claude with business and licensee data is allowed, and for which data.
- **Claude plan settings:** use Claude Team or Enterprise so admins control connectors, data retention and who has access. Review your retention settings.
- **Licensee agreements:** some licensing agreements limit how licensee sales data may be shared or processed. Check the relevant clauses before connecting production data.
