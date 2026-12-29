# Freshdesk Ticket Migrator

Freshdesk is a popular customer service SaaS platform. Fluent Support allows Freshdesk users to easily transfer their existing tickets directly into Fluent Support through an API connection. This article will guide you through the whole process.


## Import Tickets From Freshdesk 

From the **Fluent Support Dashboard**, go to **Settings** and select **Ticket Importer** from the left sidebar. Find **Freshdesk** in the list of migration options and click the **Import Tickets** button.

![Ticket migration from Freshdesk](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-1.webp)

## Configuring the Import

A popup page will appear asking for your **Freshdesk Domain** and **API Key**. To proceed, you need to retrieve these credentials from your Freshdesk account.

![Freshdesk Domain and API Key](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-2.webp)

### Get API Key and Domain

To get the **Freshdesk Domain** and **API Key,** go to your [Freshdesk](https://www.freshworks.com/freshdesk/) account.  
Go to the **Profile Icon** from the right-hand corner of the **Dashboard** and click on the **Profile Settings.**

![Profile Settings of Freshdesk](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-3.webp)

Click the **View API Key** and a robot confirmation will appear.

![View API Key](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-4.webp)

::: tip
Use the API key of a **Freshdesk administrator**. Fluent Support needs it to read who wrote each reply, and the import stops without that access.
:::

Then the **API key** will come. Simply, copy the **API key** from here.

![Your API key](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-5.webp)

Also, copy the Freshdesk’s **Domain URL** from the URL section.

![Freshdesk’s Domain URL](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-6.webp)

### Authorize and Import

Return to the **Freshdesk** popup page from the **Fluent Support Dashboard**. Paste the **Domain URL** and **API Key** copied from your Freshdesk account into the desired field, and click the **Import Tickets** button.

![Finally Import Tickets ](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-7.webp)

The import starts right away. Keep this page open while it runs. Freshdesk does not tell us how many tickets you have in total, so you see how many tickets are imported so far instead of a percentage.

![Freshdesk import in progress, showing 140 tickets imported so far](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-8.webp)

If Freshdesk asks Fluent Support to slow down, you will see a "Rate limited by the source" message with a countdown. The import continues on its own when the countdown ends.

When the import finishes, you get a notification, and the date and time of the last migration appear next to **Freshdesk**.

## What Is Imported

* **Replies:** All replies on each ticket. Private notes and forwarded messages become internal notes, so customers do not see them.
* **Images and attachments:** Images inside messages are saved on your own site, so they keep working after you close your Freshdesk account. Attachments are imported too.
* **Closed tickets:** They keep their original closing date.

## Tickets That Need Attention

One problem ticket does not stop the import. Fluent Support continues with the rest and lists the problems under **Tickets that need attention**, with the Freshdesk ticket number and the reason.

![Tickets that need attention list under Freshdesk on the Ticket Importer page](/images/migration/freshdesk-ticket-migrator/freshdesk-tickets-need-attention.webp)

* **Was not imported:** Fix the cause if you can, then run the import again. Tickets that are already imported are skipped, so you do not get duplicates.
* **Was imported without these attachments:** The ticket and its replies are in Fluent Support, but some files were left out, for example because the file type is not allowed. An internal note on the ticket lists the missing files.

## Resume a Stopped Import

If the import stops before it finishes, for example because you closed the page, you can continue from where it stopped.

1. Go to **Settings → Ticket Importer** and click **Import Tickets** next to **Freshdesk**.
2. Enter the same **Freshdesk Domain** and your **API Key**.
3. Select **An incomplete migration exists. Would you like to resume from the previous one?**
4. Click **Resume Previous Migration**.

![Configure FreshDesk Import window with the option to resume the previous migration](/images/migration/freshdesk-ticket-migrator/freshdesk-resume-import.webp)

The resume option appears only for the Freshdesk account you started with. If you see "An import from this Freshdesk account is still running", wait a minute and try again.


