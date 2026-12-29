# Managing Tickets Using Telegram

FluentSupport allows you to manage your tickets using Telegram. You can see your New Tickets Notification in your Telegram groups or a person’s Inbox and can also reply from your Telegram inbox. This article will guide you through how to connect your Fluent Support with Telegram to manage your tickets in Telegram.

> **Pro feature:** Telegram Integration is available in **Fluent Support Pro**.

## **Fluent Support Telegram Settings**

To make your Telegram Integration running, you need to get the **Bot Token** and **Group Chat ID** from Telegram. To learn how to manage your tickets using Telegram, follow the guidelines accordingly.

### Get Bot Token

First, send a text to [**@BotFather**](https://t.me/BotFather) or click the start button to start the bot in your Telegram application.

![Start button](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/start-button-1.webp)

Then **create a Bot** by sending the **‘/newbot’** command using the help message.

![Newbot command](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/newbot-command-1.webp)

Provide a **relevant name** for your bot. Next, **choose a username for your bot** that **must end with the text ‘bot’.**  
After finishing these steps, **@BotFather** will provide you with the **Bot Token** that you need to complete the next step.

![Get the Bot Token ID](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/get-the-bot-token-id-1.webp)

### Get Group Chat ID

Now you will need a **Group Chat ID** to send your notification. To do this, first, you need to **Create** a **Group** in **Telegram**.

#### Creating A New Group On Telegram

To create a new group in Telegram, follow the Screenshots & GIF below –

First, click the **New Group** button from the left-side Editor.

![New Group option](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/new-group-option-1.webp)

Now, give a **name** to your group and add the **Bot** that you **created in the previous** step as a member of the group. Press the **Create** button and your group will be created.

![Create new telegram group](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/create-new-group-gif-to-webp-converter.webp)

Now, give your bot “**Admin Acces** ” i.e., simply **make the bot admin** of your group chat.  
**Follow the GIF** below, to learn how you can make your **Bot Admin** of your group.

![Giving admin access to your bot in the Telegram group](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/give-admin-access-to-bot.gif)

After giving your Bot the **“Admin Access”** you can see the preview from **View group info** by clicking the three-dot from the right-side corner.

![Admin Preview](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/admin-preview-1-1.webp)

#### Getting the Group Chat ID

Finally, to get the **Chat ID** of your group, add [**@GetIdsBot**](https://t.me/getidsbot) as a member of this same newly created group.

To do this follow the Screenshots & GIF below step-by-step –

![Adding the GetIDs bot as a member of the Telegram group](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/add-getids-bot-as-member.gif)

After adding the GetIDs Bot as a member, it will send a message to the group with the **Group Chat ID**.

Remember, the **Chat ID starts with a minus sign (-)** , and you would have to **copy the code exactly provided by the GetIDs bot**.

![Get the Group Chat ID code](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/get-the-group-chat-id-code-1.webp)

## Configure Telegram in Fluent Support

From your **Fluent Support Dashboard**, navigate to **Settings** and select **Notification Integrations** from the left sidebar. Ensure the **Telegram** tab is active at the top of the page.

 * **Bot Token:** **Paste** the **Bot Token** you generated (via BotFather) into the **Bot Token** field.
 * **Default Group Chat ID:** Enter the **Chat ID** for the group or channel where you want to receive notifications. 

Remember, the **Chat ID starts** **with a minus sign (-)** , and you would **have to copy the code exactly provided** by the **GetIDs** **bot**.

![Configure Telegram Group with FluentSupport](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/configure-telegram-group-with-fluentsupport-1-scaled-1.webp)

::: info
After you save, the bot token shows as `********` on this page. This keeps it private from other people who can open your settings. You can change other options and save again without re-entering it. To replace it, clear the field, enter the new value and save. If Telegram rejects a new token, nothing is saved and your working settings stay in place.
:::

### Webhook Security (Automatic)

When you register the Telegram webhook in Fluent Support, a **secret token** is automatically generated and sent to Telegram. Telegram then includes this token in every webhook request it sends back to your site, and Fluent Support verifies it before processing any replies.

You do not need to configure anything manually — this happens automatically when you click the register webhook button. If you re-register the webhook, a new secret token is generated and registered with Telegram.

::: tip
If you set up the integration before version 2.2.0, re-registering your Telegram webhook applies the improved security automatically. Go to **Notification Integrations → Telegram** and click the register/update webhook button.
:::

A brief explanation of other options mentioned above –

* **Notification Events:** Using this option, choose for which instances you want to be notified through Telegram. The available notification events are – **Ticket Created** , **Ticket Closed** , **Replied by Customer** , and **Agent Assigned To Ticket**.

* **Test Message** : You can also insert any text message to test whether you connected your telegram successfully or not. After you click the **Save Telegram Settings** if**** the settings are correct, you will see a message in your Telegram, and the settings will be saved.

* **Enable Telegram Notifications:** Enable this option, to make sure you get the telegram notifications.
* **Enable Reply From Telegram (Agent can directly reply from telegram):** You can also enable this option, so that your support agents can directly reply from Telegram.

## Reply Tickets From Telegram

To reply to any tickets directly from Telegram, follow the steps with screenshots below –

**Note:** If **you** or **your agents** want to**get notifications** in your/their **individual inbox** , **you** or**any agents** must **send** a **test** **message** (e.g., Hi) to the **Bot** that you have **created and added to the group**. This will enable the bot to forward telegram replies to the original tickets in the support portal.

First, you need to add your support agent’s **Telegram Chat ID** to their profile.  
To get the Telegram **user chat ID** , send a message to [**@GetIdsBot**](https://t.me/getidsbot) and it will return the message with the ID. Copy the **Chat id**.

![Get Telegram Chat ID from GetIDs Bot](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/get-telegram-chat-id-from-getids-1.webp)

Now, go to **Support Staff** under the **Settings** from your Fluent Support Dashboard, and click on the **Pencil Icon** of your desired agent/s whom you want to give access to reply tickets directly from telegram.

![Support Staff from Global Settings](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/support-staff-from-globl-settings-1-scaled-1.webp)

Scroll down to the **Telegram Integration** option, paste the **Chat Id** you have copied before into the Telegram Chat ID field, and click the Update button. Now your chosen agent/agents can reply to tickets from Telegram.

![Telegram Chat ID Field](/images/integrations-channels/messaging-apps/managing-tickets-using-telegram/telegram-chat-id-field-1-scaled-1.webp)
