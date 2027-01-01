# Managing Email Notifications

With Fluent Support, you can set up **Email Notifications** that will send automated emails to customers, admins, or support agents based on certain actions such as a new Ticket created, a Ticket replied to by an agent, a ticket closed by an agent, etc. 

This article will help you through the steps required to learn the whole process.

## Set & Customize Your Email Notifications 

From the Fluent Support **Dashboard** , go to **Business Inboxes** , select your desired business inbox, and click on the **Setting Icon**.

![Open the settings of  the desired business inbox](/images/email-notifications/managing-email-notifications/email-notification-1.webp)

Here are your **Email Settings** from where you can customize your email notification. To know the **Detailed Functionalities** of **Email Settings** , read this [Documentation](/web-and-email-settings-in-business-inbox).

![Open Email Settings](/images/email-notifications/managing-email-notifications/email-notification-2.webp)

Choose the **Notification Type** from the list of email notifications that suits your needs.

![Choose from all the Notification Types](/images/email-notifications/managing-email-notifications/email-notification-3.webp)

A brief explanation of the Settings of the Above-Mentioned Email Notifications List:

 * **Ticket Created (To Customer):** When a customer creates a new ticket, they will receive an email notification.  
 * **Replied by Agent (To Customer)** : When an agent replies to a ticket, the customer will receive an email notification.  
 * **Ticket Closed by Agent (To Customer)** : When an agent closes a ticket, the customer will receive an email notification.  
 * **Ticket Created (To Admin):** When a customer submits a new ticket, the admin will receive an email notification.  
 * **Replied by Customer (To Agent/Admin)** : When a customer replies to a ticket, the assigned **Agent or Admin** will receive the email as a notification.  
 * **Ticket Agent Change (To Agent):** When a ticket agent changes, the agent/s will receive an email notification.  
 * **Ticket Created by Agent (To Customer):** When an agent creates a ticket, the customer will receive an email notification. The email subject is the ticket title.

## Agent Signature in Email Templates

An agent's signature is added to an email only where you place the <code v-pre>{{agent.signature}}</code> smartcode in the template, usually at the end of the **Replied by Agent (To Customer)** message. It is not appended automatically, so a reply shows exactly one sign-off.

> [!WARNING]
> If you upgraded and your email template was saved in an earlier version, the signature stays missing until you add <code v-pre>{{agent.signature}}</code> to the template.

To set up an agent's signature text, see [Adding Support Staff Agents](/adding-support-staff-agents#agent-signature).

![Setup agent signature](/images/email-notifications/managing-email-notifications/shortcode-agent-signature-4.webp)

## Agent Smartcodes

You can use these agent smartcodes in your email templates:

| Smartcode | What it shows |
|---|---|
| <code v-pre>{{agent.first_name}}</code> | First name |
| <code v-pre>{{agent.last_name}}</code> | Last name |
| <code v-pre>{{agent.full_name}}</code> | Full name |
| <code v-pre>{{agent.email}}</code> | Email address |
| <code v-pre>{{agent.title}}</code> | Title |
| <code v-pre>{{agent.photo}}</code> | Link to the agent's photo |
| <code v-pre>{{agent.signature}}</code> | Signature, if it is enabled for the agent |

To show a default text when a value is missing, add it after a `|`. For example, <code v-pre>{{agent.first_name|there}}</code> shows "there" when the ticket has no assigned agent. The signature smartcode has no default text; it stays empty.

::: warning
From **version 2.5.3**, no other agent field is shown in emails. If your template uses one, such as the agent's address or note, that spot shows its default text or stays empty.
:::

## Smartcodes in Agent Replies

Some smartcodes work differently when an agent uses them in a reply, a saved reply or a workflow reply. This keeps private details away from the customer and the team:

| Smartcode | In email templates | In agent and workflow replies |
|---|---|---|
| <code v-pre>{{ticket.public_url}}</code> | Direct link that can open the ticket without a login | Normal ticket link, which asks for a login |
| <code v-pre>{{customer.note}}</code> and other private customer fields, such as the IP address | Shows the value | Shows its default text or stays empty |

::: info
This changed in **version 2.5.3**. Your email templates work as before.
:::

## Sender Name

Agent replies use the **From Name** chosen in the business inbox's **Inbox Settings** (inbox name, replying agent's name, or custom). Automatic emails always use the inbox name. See [Web & Email-Based Settings in Business Inbox](/web-and-email-settings-in-business-inbox) for details.

