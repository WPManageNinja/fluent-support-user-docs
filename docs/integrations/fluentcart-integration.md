# FluentCart Integration


---

**FluentCart** is a high-performance e-commerce plugin built for **WordPress** , designed to give you full control of your store while keeping things fast, scalable, and simple. The integration with Fluent Support allows agents to view the **purchase history** of any FluentCart user and enables customers to open tickets for issues related to specific FluentCart products or orders.

In this guide, you’ll learn how to integrate **FluentCart with Fluent Support**, access purchase details directly from the ticket sidebar, create custom fields for FluentCart products and orders, and automate workflows to enhance your support process.

## FluentCart Integration With Fluent Support 

To integrate FluentCart into Fluent Support, follow the steps with screenshots below —

>[!Note]
>You don’t need to perform any integration yourself. It will happen automatically if the **FluentCart** plugin is already installed on your site.

### **FluentCart Purchase Widget in Ticket Sidebar** 

When a customer submits a ticket, the integration automatically displays a **Purchases** widget in the agent’s ticket view sidebar. 

You can click on a specific **order ID** to be taken directly to the full order details page within FluentCart.

![FluentCart order information in the ticket sidebar](/images/integrations-channels/core-integrations/fluentcart-integration/fluentcart-product-information-in-cart-scaled-1.webp)

This widget shows the customer’s Lifetime Value, purchase count, and a list of their recent purchases from FluentCart.

![FluentCart purchase details widget showing lifetime value and recent orders](/images/integrations-channels/core-integrations/fluentcart-integration/product-order-details-02-scaled.webp)

## Create Custom Fields for FluentCart 

> **Pro feature:** Custom fields are available in **Fluent Support Pro**.

> [!Note]
>To allow customers to select specific orders or products when submitting a ticket, you must **Create Custom Fields** in your **Fluent Support** site for **FluentCart**.

This feature is essential for collecting detailed information from customers at the moment they submit a ticket. It lets you add a dropdown field to your support form, allowing customers to choose the specific **FluentCart** product or order they need assistance with. 

This gives your support agents instant context and helps you create powerful automated workflows based on the customer’s selection.

From the **Fluent Support** Dashboard, go to **Settings** , select **Custom Fields** , and click the **\+ Add New Field** button.

![Custom Fields settings with the Add New Field button](/images/integrations-channels/core-integrations/fluentcart-integration/custome-filed-03-scaled.webp)

Choose the **Field Type** from the dropdown menu that suits your needs (**FluentCart Products** or **FluentCart Orders**) and click the **Add** button.

>[!Note]
>Make sure your WordPress site has FluentCart installed and activated to proceed.

![Choosing a FluentCart field type for a new custom field](/images/integrations-channels/core-integrations/fluentcart-integration/add-new-custom-field-04-scaled.webp)

Give your **Field Type** a **Public Label** (e.g., “Select Your Product”) and configure additional fields as necessary. Also, you can enable **Conditional logic** if required. To save all the settings, click the **Add** button.

![Configuring the public label of a FluentCart custom field](/images/integrations-channels/core-integrations/fluentcart-integration/add-new-custom-filed-05-scaled.webp)

A successful confirmation message will appear. Now, you can edit or delete the **custom ticket fields** here.

![FluentCart custom ticket fields listed after saving](/images/integrations-channels/core-integrations/fluentcart-integration/custom-ticket-fields-06-scaled-1.webp)

## Workflow Trigger and Actions for FluentCart 

> **Pro feature:** Workflows are available in **Fluent Support Pro**.

You can create automatic workflows that trigger based on the FluentCart product or order selected in a custom field.

From the **Fluent Support** Dashboard, click to the **More** option from the top menu bar and select the **Workflow** option. 

![Access the Workflow](/images/integrations-channels/core-integrations/fluentcart-integration/access-the-workflows.webp)

Here you will all the workflows. Now, click to the **Create New** button from the right side.

![ADD New WordkFlow](/images/integrations-channels/core-integrations/fluentcart-integration/add-new-workflow-07-scaled.webp)

A popup will appear. Now, give your workflow a name and select the **Automatic** Workflow Type. Automatic workflows run based on selected ticket events. Click the **Create Workflow** button.

![Create Workflow](/images/integrations-channels/core-integrations/fluentcart-integration/create-worflow.webp)

Under **Set Your Trigger & Conditions**, select a **Workflow Trigger** , such as **On Ticket Creation, On Customer Response,** or **On Ticket Closed**.

Next, set the **Conditions**. Select your FluentCart custom field (e.g., **fc_products** or **fct_order**) from the dropdown, choose an operator (like **Equal**), and select the specific product or order that should trigger this workflow.

Next, set the **Conditions**. Select your FluentCart custom field (e.g., **fc_products** or **fct_order**) from the dropdown, choose a conditional**** rule (like Equal), and select the specific product or order that should trigger this workflow.

Finally, under **Workflow Actions (Tasks)** , define what should happen when the trigger and conditions are met (e.g., **Assign Agent** , **Add Tag(s)** , or **Add Response**).

Click **Update Workflow** to save and activate your workflow. If you want to make your workflow actions live, be sure to toggle the **Publish** option to enable and publish it.

![Setting the FluentCart trigger in a workflow](/images/integrations-channels/core-integrations/fluentcart-integration/set-trigger-09.webp)

### FluentCart Commerce Conditions in Workflows

In addition to using custom fields as conditions, Fluent Support also provides a dedicated **FluentCart** condition group in the workflow builder. These native commerce conditions check purchase history directly — no custom field needed.

The available FluentCart conditions are:

- **Customer Purchased Product** — matches customers who have purchased a specific FluentCart product. You can search and select one or more products.
- **Customer Purchased Package (Variation)** — matches customers who purchased a specific product variation, such as a particular pricing tier or bundle.
- **Customer Has Active License** — a Yes/No condition that checks whether the customer holds an active license. This condition requires the FluentCart licensing module (available in FluentCart Pro).

![FluentCart conditions in the workflow builder](/images/integrations-channels/core-integrations/fluentcart-integration/fluentcart-workflow-commerce-conditions.webp)

::: tip
**Custom fields vs. commerce conditions:** Custom fields are useful for letting customers *select* which product or order they need help with when submitting a ticket. Commerce conditions are useful for triggering workflows based on what customers *actually own* — verified against purchase records, not just what they typed. Use them together for the most accurate automation.
:::

### Integrate Customer Portal into FluentCart Dashboard 

You can also provide a seamless experience for your customers by adding a link to your support portal directly within their FluentCart customer dashboard.

From the **Fluent Support Dashboard**, go to **Settings > Global Settings**. Scroll down and you will find a option **Add support link to Fluent Cart account navigation**. Enable this setting and click **Save Settings** button.

![Global Settings option to add a support link to the FluentCart account navigation](/images/integrations-channels/core-integrations/fluentcart-integration/business-settings-11-1.png)

Once your custom fields are active and the portal is integrated, customers can navigate to the **Support** tab in their FluentCart account.

![Support tab in the customer FluentCart account](/images/integrations-channels/core-integrations/fluentcart-integration/support-portal-10-1.webp)

### **Product and Order Selection in Tickets** 

Now, click to the **Create Ticket** button to create a new ticket. 

On the “Submit a Support Ticket” form, they will now see the new custom fields you created (e.g., **fct_order** and **fc_products**). This allows them to select the specific product or order they need help with.

![Submit a Support Ticket form with FluentCart order and product fields](/images/integrations-channels/core-integrations/fluentcart-integration/submit-a-support-ticket-10.webp)

After the ticket is submitted, the selected product or order will be clearly displayed under “Additional Info” inside the ticket view. This gives both the customer and your support agents immediate context about the issue.

This is how the integration of **FluentCart** with **Fluent Support** works!


---

