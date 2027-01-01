# FluentCommunity Integration

Integrating **FluentCommunity** with **Fluent Support** creates a more efficient and context-rich support experience. When connected, you can automate ticket routing based on a user’s course, provide your support agents with community details directly within the ticket view, create tickets from community posts and comments, and embed the Fluent Support portal inside your FluentCommunity space.

::: tip Use Case
A student taking your “Advanced SEO” course submits a support ticket and selects the course from a dropdown. A workflow rule can automatically assign this ticket to your SEO specialist. When the agent opens the ticket, they instantly see a **FluentCommunity Widget** confirming the student is on “Lesson 5: Link Building,” giving them full context to resolve the issue quickly and effectively.
:::

## Embed Fluent Support in FluentCommunity

If your support community lives inside a FluentCommunity space, you can make Fluent Support accessible directly there. When this is set up, ticket links in email notifications redirect customers into FluentCommunity instead of a standalone portal page.

### Set FluentCommunity as the Portal Destination

1. Go to **Fluent Support** from your WordPress dashboard.
2. Open **Settings** and click **Global Settings** from the left sidebar.
3. Under **Customer Portal Destination**, select **FluentCommunity Portal**.
4. A **FluentCommunity Portal URL** will appear below the option. Click **Copy** to copy it.
5. Click **Save Settings**.

![FluentCommunity Portal destination with the portal URL](/images/integrations-channels/core-integrations/fluent-community-integration/fc-portal-destination.webp)

::: info
The **FluentCommunity Portal** option only appears when FluentCommunity is installed and active on your site.
:::

### Add the Portal URL to FluentCommunity Navigation

After copying the URL from the previous step:

1. Go to your **FluentCommunity** settings.
2. Open the navigation or menu settings for your community space.
3. Add a new menu item and paste the Fluent Support portal URL as the link.
4. Save the FluentCommunity menu.

Your community members can now open and manage their support tickets without leaving FluentCommunity.

## Create Support Tickets From Posts and Comments

When a member asks for help in a community post or comment, you can turn that post or comment into a support ticket in one click. The ticket is opened for the member who wrote it.

### Turn On the Option

1. Go to **Fluent Support** from your WordPress dashboard.
2. Open **Settings** and click **Global Settings** from the left sidebar.
3. Tick **Create Support Tickets from FluentCommunity**.
4. Click **Save Settings**.

<!-- TODO screenshot: Global Settings with the "Create Support Tickets from FluentCommunity" checkbox ticked; save to /images/integrations-channels/core-integrations/fluent-community-integration/fc-create-ticket-setting.webp -->

::: info
This option only appears when FluentCommunity is installed and active. Once it is on, the menu item is shown to community **moderators** who are also Fluent Support agents with permission to manage tickets.
:::

### Create a Ticket

1. Open the post or comment in FluentCommunity.
2. Open its menu (the three dots) and click **Create Support Ticket**.

   ![The FluentCommunity post menu with the Create Support Ticket option](/images/integrations-channels/core-integrations/fluent-community-integration/fc-create-ticket-menu.webp)

3. A confirmation asks **Create a support ticket for** the author's name. Keep **Email the author about the new ticket** ticked to send the member the usual new ticket email, or untick it to create the ticket silently.
4. Click **Create Ticket**.

   ![The Create Support Ticket confirmation with the Email the author about the new ticket checkbox](/images/integrations-channels/core-integrations/fluent-community-integration/fc-create-ticket-confirm.webp)

A message confirms the new ticket number. Click the message to open the ticket in Fluent Support.

### What the Ticket Contains

* **Customer:** The author of the post or comment. If they are not a customer yet, Fluent Support adds them.
* **Subject:** The post title. A ticket from a comment uses the title of the post it belongs to. If the post has no title, the start of the message is used.
* **Message:** The text of the post or comment, followed by a link to the original community post.
* **Source:** The ticket shows **FluentCommunity** as its source.

### One Ticket Per Post or Comment

Each post or comment can have only one ticket. After a ticket is created, its menu shows **View Ticket #** followed by the ticket number instead of **Create Support Ticket**. If you cannot open that ticket, for example because of your inbox permissions, the menu shows **Support ticket exists**.

::: tip
A ticket can only be created when the author has an email address and is an active community member.
:::

## Creating Custom Ticket Fields for FluentCommunity Courses

> **Pro feature:** Custom fields for FluentCommunity courses are available in **Fluent Support Pro**.

This first step allows you to add a special field to your support portal, enabling customers to select their specific FluentCommunity course when submitting a ticket.

### Accessing Custom Ticket Fields

Navigate to **Settings** within your **Fluent Support** dashboard and choose **Custom Fields** from the side menu. Click the **Add New Field** button to open the settings modal.

![FluentCommunity Integration](/images/integrations-channels/core-integrations/fluent-community-integration/custom-field-1-scaled-1.webp)

### Configuring the FluentCommunity Course Field

A modal window titled **Add New Custom Field** will appear. In the **Field Type** dropdown menu, you must select **Fluent Community Courses** or **FluentCommunity user Course**.

![Add New Custom Field modal with a FluentCommunity field type selected](/images/integrations-channels/core-integrations/fluent-community-integration/custom-field-2-scaled-1.webp)

Now, enter the requirement details below:

  * **Filed Type:** This dropdown allows you to select the type of field you want to create. In this case, it’s set to integrate with **Fluent Community Courses** or**Fluent Community User Courses.**
  * **Public Label:** This is the label that will be shown to the end users (customers or users filling the form). It should clearly describe the purpose of the field.
  * **Admin label (optional):** This label is visible only to admins or support agents.
  * **Slug (optional):** This is the unique identifier for the custom field. It’s auto-prefixed with cf_, and once saved, **it cannot be changed**.
  * **Placeholder:** Optionally, add **Placeholder** text to guide your users (e.g., “Select your course here”).
  * **This is an agent only field:** If you check the This is an agent only field option, the field will only be visible to **support agents** , not to the end user.
  * **Enable Conditional Logics:** If checked, the user **must** fill out this field before submitting the form.
  * **Required:** Check the **Required** box if you want to make course selection mandatory for ticket submission. 

After that, click the green **Add** button at the bottom to save and create the custom field. Customers see only your published courses in this field. Draft courses are not listed.

![Saving the new FluentCommunity custom field](/images/integrations-channels/core-integrations/fluent-community-integration/custom-field-3-scaled-1.webp)

## Creating an Automation Workflow with the Custom Field

> **Pro feature:** Workflows are available in **Fluent Support Pro**.

With your new custom field, you can now create workflows to automate actions based on the course a customer selects.

From your Fluent Support dashboard, navigate to **More** option. In the dropdown you will find **Workflows**. Simiply click on it.

![Access Workflow](/images/integrations-channels/core-integrations/fluent-community-integration/access-workflows.webp)

Here, you will see all the available workflows. Now, click the **Create New** button.

![Create Workflows](/images/integrations-channels/core-integrations/fluent-community-integration/workflows-4-scaled-1.webp)

### Defining Workflow Details

In the pop-up, provide a **Workflow Name**. Select **Automatic** as the **Workflow Type**. Next, click the **Create Workflows** button.

![Creating an automatic workflow for FluentCommunity](/images/integrations-channels/core-integrations/fluent-community-integration/workflows-5-scaled-1.webp)

### Setting Triggers and Conditions

**Workflow Trigger:** Choose the event that will start the workflow from the dropdown option.

**Conditions:** In the condition section, you can add conditions that refine **when** this workflow should run. The dropdown under **“Select”** will allow you to pick condition types (e.g., ticket category, tag, assigned agent, etc.).  

You can add conditional logic by using: **\+ OR** (for alternative conditions) or **+** **AND** (for combining multiple conditions that must all be true).

**Workflow Actions** : You can then define the **Actions** that should run when the conditions are met, such as assigning the ticket to a specific agent from the dropdown option. Also you can add multiple actions by clicking the **Add Another Actions** button.

Once all complete, save the workflow. Don’t forget to enable the Status draft to published.

For additional details regarding workflow functionalities, please refer to this [article](/workflows-automations).

![FluentCommunity workflow conditions and actions](/images/integrations-channels/core-integrations/fluent-community-integration/workflows-6-scaled-1.webp)

## FluentCommunity Widget in the Ticket Section

> **Pro feature:** The FluentCommunity courses widget is available in **Fluent Support Pro**.

Once integrated, a dedicated “Fluent Community Courses” widget will be visible to agents within the individual support ticket view.

### Widget Visibility

When an agent opens a support ticket, the FluentCommunity Widget will appear on the right sidebar, providing immediate context about the customer’s course enrollments.

### Information Displayed

This widget displays key information related to the customer’s FluentCommunity engagement, including:

  * **Course Name:** The title of the enrolled course.
  * **Progress:** The customer’s progress within the course.
  * **Enrolled At:** The date when the customer enrolled in the course.

![FluentCommunity course details shown in the ticket sidebar](/images/integrations-channels/core-integrations/fluent-community-integration/preview-7-scaled-1.webp)


