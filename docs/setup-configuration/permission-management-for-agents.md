# Permission Management for Agents

Fluent Support allows you to set specific permissions for **Agents** , similar to user role management. Based on your permission, the agent can view or access specific features or settings of the plugin. This article will explain the roles or permissions of agents to help you choose what permissions you should set for your support agents.

If you don’t have any agents, you can [**Add Support Staff** /**Agents**](/adding-support-staff-agents) anytime.

## Permissions For Agents/Staff 

First, go to **Settings → Global Settings** , click on the **Support Staff** settings option from the left sidebar, and open a specific agent’s **Editor** page by clicking the **Pencil Icon**. 

![Support satff](/images/setup-configuration/agents-permissions/permission-management-for-agent/specific-support-staff-scaled-1.webp)

Now, here you will find all the options under **All Permissions dropdown** from where you can **give** your **agents permissions** or **restrictions** to access these roles just by **enabling** or **disabling** the **checkbox**.

Once you are done, hit the **Update** button to save all changes.

![Permissions for Agents](/images/setup-configuration/agents-permissions/permission-management-for-agent/permissions-for-agents-1-1.webp)


**A brief explanation of all the above-mentioned Permissions –**

### Tickets Permissions 

  * **View Dashboard:** This allows the agent to view the full dashboard.
  * **Manage Own Tickets:** Only allows for managing the agents’ own assigned tickets.
  * **Manage Unassigned Tickets:** This allows the agent to manage the unassigned tickets.
  * **Manage Others Tickets:** This allows the agent to manage other agent/s tickets.
  * **Assign Agents:** This allows the agent to assign agents for a specific tickets.
  * **Delete Tickets & Individual Responses:** Gives the agent the ability to delete tickets.
  * **Merge Tickets:** Allow the agents to merge the tickets.
  * **Split Tickets:** Gives the permission to split the tickets.
  * **Draft Reply:** Using this permission, agents can keep their replies as draft.
  * **Approve Draft Reply:** This permission allows agents to approve other agents’ draft replies.
  * **Reply as Another Agent:** Lets the agent [send a reply in a teammate's name](/view-manage-ticket-entries#reply-as-another-agent). The customer sees the teammate, and your team sees who sent it. It also needs **Manage Others Tickets** and **Assign Agents**. Without both, this permission is turned off when you save.
  * **View Tickets (Read Only):** This allows the agent to view the contents of tickets without having the ability to reply, edit, or modify them.

![The Reply as Another Agent permission in the Edit Staff window, with its tooltip listing the required permissions](/images/setup-configuration/agents-permissions/permission-management-for-agent/reply-as-another-agent-permission.webp)

### Workflow Permissions 

  * **Manage Workflows:** Allows the agent to create Workflows. Workflows can use all ticket actions and data, such as deleting tickets, even if the agent doesn't have the separate permission.
  * **Run Workflows:** This allows the agent to run Workflows.
  * **Manage Saved Replies:** The agent can add and delete saved replies.

### Settings 

  * **Manage Overall Settings:** The agent can access and make changes in the Business and global settings. This includes the connections to other services, such as Slack and WhatsApp, which handle tickets from all business inboxes. Together with **Access Private Data**, it also lets the agent add, edit and delete [Agent Groups](/agent-group).
  * **Access Private Data (Customers, Agents):** The agent can access all the customer and other agent data that are stored in Fluent Support. 

## Reporting 

  * **View All Reports:** This allows the agent to view all the reporting and stats in Fluent Support.
  * **View Activity Logs:** This allows the agent to view the activity log. 
  * **View Agent Today’s Performance:** This allows the agent to show day-wise performance. 

> [!IMPORTANT]
> The advanced report pages — **Ticket Overview**, **Agent Performance**, **Product Insight**, **Business Boxes**, **Activity**, **Time Sheet** and **AI Ticket Audit** — require **both** the **View All Reports** permission **and** the **Access Private Data (Customers, Agents)** permission listed under [Settings](#settings) above.
>
> An agent who is missing either permission does not see those pages in the Reports sidebar at all, and cannot reach them directly. [Personal Reports](/personal-report) is unaffected — every agent can always see their own numbers.

### Restrictions 

  * **Business Inbox Access Restriction:** Using this option, you can restrict the access for agents to reply any specific business inbox or inboxes tickets.