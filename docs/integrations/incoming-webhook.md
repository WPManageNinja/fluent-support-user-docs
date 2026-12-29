# Incoming Webhook

The **Incoming Webhook** feature of Fluent Support allows users to create tickets automatically from an external platform or server using a **FORM-type** request format. This article will guide you through the whole process of doing it.

> **Pro feature:** Incoming Webhook is available in **Fluent Support Pro**.

## Get The Incoming Webhook Link

From the **Fluent Support Dashboard** go to **Settings** , select **Incoming Webhook** from the left sidebar, and you will see a webhook link on that page. Now select **Business Box** and copy the **Webhook Link** to start using it.

![Incoming WebHook from Global Settings under Fluent Support dashboard](/images/integrations-channels/core-integrations/incoming-webhook/global-settings-incoming-webhook-select-business-nox-copy-url-scaled.webp)

## Regenerate The Webhook Link

You can also **Regenerate** the **Webhook** **Link** by clicking on the **Refresh** button. If you regenerate a new URL, you must change all your used webhook links with the new one.

![Regenerate The Webhook Link](/images/integrations-channels/core-integrations/incoming-webhook/regenerate-url-refresh-icon-scaled-1.webp)

## How To Send Data Using Incoming Webhook

You can use any external platform that suits your needs to send data using the Incoming Webhook feature. E.g., here, I used [**Postman**](https://www.postman.com/) as an external platform.

To use this Incoming Webhook, choose **Post** as the **Request Method** and **Form-data** as the **Request Format**.  
Then, paste the **Webhook Link,** map the **Key** field following the Incoming Webhook’s **Field Key,** and enter the appropriate **Value** that suits your needs. Finally, click on the **Send** button to create the ticket.

![Send Data Using Incoming Webhook](/images/integrations-channels/core-integrations/incoming-webhook/send-data-using-incoming-webhook-postman-platform-1.webp)

Here, you can see a **ticket** is **created** **automatically** in Fluent Support.

![Automatically created ticket](/images/integrations-channels/core-integrations/incoming-webhook/ticket-created-in-fluent-support-1.webp)

### Accepted Fields

The webhook accepts only the fields below. You can also find them under **Fillable Fields** on the **Incoming Webhook** settings page.

| Field | Field Key |
|---|---|
| Ticket Title (required) | `title` |
| Ticket Content (required) | `content` |
| Ticket Priority | `priority` |
| Customer Email (required) | `sender[email]` |
| Customer First Name | `sender[first_name]` |
| Customer Last Name | `sender[last_name]` |
| Customer Title | `sender[title]` |
| Customer Address Line 1 | `sender[address_line_1]` |
| Customer Address Line 2 | `sender[address_line_2]` |
| Customer City | `sender[city]` |
| Customer State | `sender[state]` |
| Customer Zip | `sender[zip]` |
| Customer Country | `sender[country]` |
| Ticket Custom Field | `custom_fields[custom_field_slug]` |

Attachments (`attachments`) are accepted too. Any other field is ignored, including CC addresses and extra `sender` fields.

If you send a priority that your site does not offer, the ticket is saved with the **normal** priority.

### Webhook Response

When the request succeeds, the response returns only the `type`, the `message`, and the IDs (`ticket_id` and `response_id`), where they apply. It does not include customer or ticket details.

::: warning
This changed in **version 2.5.3**. Earlier versions accepted extra fields and returned the full ticket and customer details. If your integration sends other fields or reads customer details from the response, update it before you update Fluent Support Pro.
:::

## How To Reply Ticket Using Incoming Webhook

Customers can also reply to a ticket using the incoming webhook. However, some mandatory things are required to reply to a ticket.  
  
This includes the **Customer** **email** , **Ticket** **content** , **Ticket** **title** , and ensuring that the **Ticket** **Title** is the same as the one you used while creating the ticket. Here, you can see a reply is sent to the previously created ticket from **Postman** using **Incoming Webhook.**

![Reply Ticket Using Incoming Webhook](/images/integrations-channels/core-integrations/incoming-webhook/reply-ticket-using-incoming-webhook-postman-1.webp)

Here, you can see a **reply is added** to the ticket by a user in Fluent Support.

![Added reply in Fluent Support](/images/integrations-channels/core-integrations/incoming-webhook/replied-added-to-fluent-support-portal-scaled-1.webp)


---

