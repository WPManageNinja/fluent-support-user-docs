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

Then the **API key** will come. Simply, copy the **API key** from here.

::: tip
Use the API key of a Freshdesk **administrator**. With a more limited key, Freshdesk may not let Fluent Support read who wrote a reply.
:::

![Your API key](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-5.webp)

Also, copy the Freshdesk’s **Domain URL** from the URL section.

![Freshdesk’s Domain URL](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-6.webp)

### Authorize and Import

Return to the **Freshdesk** popup page from the **Fluent Support Dashboard**. Paste the **Domain URL** (starting with `https://`) and **API Key** copied from your Freshdesk account into the desired field, and click the **Import Tickets** button.

![Finally Import Tickets ](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-7.webp)

Congratulations, you are now ready to proceed! The importation of tickets will begin, and a notification will be sent once all your tickets have been successfully imported.

Here, you can see all the **Tickets** are **Imported** and the migration date & time are displayed as well.

![Preview of Imported Tickets from Freshdesk](/images/migration/freshdesk-ticket-migrator/freshdesk-migrate-8.webp)

## If the Import Slows Down or Stops

**Freshdesk limits requests.** Freshdesk allows only a certain number of requests at a time. When you reach the limit, the import shows a countdown and continues by itself. Keep the page open. If the limit lasts too long, the import stops and saves its progress.

**The import stopped early.** Click **Import Tickets** again and enter the same domain and API key. If you see **An incomplete migration exists**, tick the checkbox and click **Resume Previous Migration**.

**Some tickets need attention.** One failed ticket does not stop the import. When it finishes, the **Tickets that need attention** list under Freshdesk shows each problem with its reason, such as a ticket that was not imported or an attachment that could not be downloaded. Run the import again to retry tickets that were not imported. Tickets already imported are skipped, so you won't get duplicates.

![The Tickets that need attention list under Freshdesk on the Ticket Migration Settings screen](/images/migration/freshdesk-ticket-migrator/freshdesk-tickets-need-attention.webp)

This is how you can migrate your all tickets from **Freshdesk** to Fluent Support!  


