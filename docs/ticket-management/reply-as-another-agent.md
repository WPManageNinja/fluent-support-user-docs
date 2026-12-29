# Reply as Another Agent

**Reply as Another Agent** lets you send a reply in a teammate's name. The customer sees only the teammate. Your team always sees who really sent the reply.

This helps when a teammate is away and you answer their ticket, or when a customer should keep hearing from the same person.

::: info
Available from **Fluent Support 2.5.3**, in both the free and Pro versions.
:::

## Before You Start

Administrators can use this feature right away. Every other agent needs three permissions:

* **Reply as Another Agent**
* **Manage Others Tickets**
* **Assign Agents**

An administrator can turn them on from **Global Settings → Support Staff**. Click the pencil icon next to the agent, select the permissions, and click **Update**. See [Permission Management for Agents](/permission-management-for-agents).

::: warning
**Reply as Another Agent** works only together with the other two permissions. If either one is missing when you click **Update**, it is turned off.
:::

## Send a Reply in a Teammate's Name

1. Open the ticket, click the reply bar, and write your reply.
2. Click the arrow (**More send options**) next to the **Reply** button.
3. Choose **Reply as…**.

![Send menu next to the Reply button with the Reply as option highlighted](/images/ticket-management/daily-operations/reply-as-another-agent/reply-as-menu.webp)

4. Pick the teammate. Use **Search agents** if your team is large. The agent assigned to the ticket is marked **Assigned**.

![Reply as agent list with Jane Kim highlighted](/images/ticket-management/daily-operations/reply-as-another-agent/reply-as-pick-agent.webp)

5. Check the name before you send. The button changes to **Reply as** followed by the teammate's first name, and **Sending as** shows their full name.
6. Click **Reply as [name]** to send the reply, or **Reply as [name] and close** to send it and close the ticket.

![Reply box ready to send as Jane Kim, with the Reply as me link to switch back](/images/ticket-management/daily-operations/reply-as-another-agent/reply-as-selected.webp)

Changed your mind? Click **Reply as me** before you send to go back to your own name.

::: tip
The list shows only agents who can reply on this ticket themselves. If a teammate is missing, check their ticket permissions and their Business Inbox restrictions.
:::

## What the Customer Sees

In the Customer Portal, the customer sees the teammate's name and photo. In the reply email, any agent details in your template, such as the name or signature, are the teammate's. Nothing tells the customer that someone else sent the reply.

::: info
The sender name of the email follows the **From Name** setting of the [Business Inbox](/web-and-email-settings-in-business-inbox). By default this is the inbox name. The teammate's name appears there only if you chose **Replying agent's name** or a custom name that includes it.
:::

![The same reply in the Customer Portal, showing only Jane Kim](/images/ticket-management/daily-operations/reply-as-another-agent/reply-as-customer-view.webp)

## What Your Team Sees

On the ticket, your team can always tell who sent the reply:

* The reply has a **Sent by** label with the real sender's name.
* The ticket activity has a line such as "Alex Rivera replied as Jane Kim".
* If you also closed the ticket, your team sees that you closed it.

![Reply by Jane Kim with a Sent by Alex Rivera label, and the matching activity line below it](/images/ticket-management/daily-operations/reply-as-another-agent/reply-as-sent-by.webp)

The teammate also gets a "replied as you" notification when [Internal Notifications](/internal-notifications) are turned on.

## Good to Know

* **Unassigned tickets:** The first reply assigns the ticket to the teammate you reply as, not to you.
* **Replies only:** Internal notes, drafts, [scheduled replies](/scheduled-replies) and bulk replies always use your own name. **Schedule reply…** is disabled while a teammate is selected.
* **One reply at a time:** After you send, the reply box goes back to your own name.
* **AI agents:** An AI client connected through [MCP](/mcp-for-ai-agents) can also reply as another agent, with the same permissions and rules.

## Related

* [View & Manage Tickets](/view-manage-ticket-entries)
* [Permission Management for Agents](/permission-management-for-agents)
* [Internal Notifications](/internal-notifications)
