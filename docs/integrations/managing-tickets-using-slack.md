# Managing Tickets Using Slack

Fluent Support Pro can send ticket notifications to a Slack channel, and your agents can reply to tickets right from Slack. Each new ticket starts a thread in the channel. A reply in that thread is added to the ticket.

> **Pro feature:** Slack Integration is available in **Fluent Support Pro**.


## Before You Start

Make sure that:

* Fluent Support Pro is installed and activated.
* You can create apps in your Slack workspace.
* Your WordPress site is publicly reachable over the internet. Slack must reach your site to deliver replies.

> [!NOTE]
> On a local development address, such as `.local` or `localhost`, notifications still arrive in Slack. Replies from Slack will not work.

## Step 1: Create the Slack App

Go to [Slack API: Your Apps](https://api.slack.com/apps), log in, and click **Create New App**. In the **Create new app** window, choose **Paste a manifest**. You don't need the other options. Then click **Continue**.

![Create new app, Paste a manifest](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-create-new-app-paste-manifest.webp)

A manifest is a short settings file. It creates the app with the right name and permissions for you, so you don't have to add them one by one. You don't need to understand or edit it.

In the **Create from a manifest** window:

1. Keep the **JSON** tab selected.
2. Click inside the editor, select all the existing text, and delete it.
3. Copy the manifest below and paste it into the editor.

```json
{
    "display_information": {
        "name": "Fluent Support"
    },
    "features": {
        "bot_user": {
            "display_name": "Fluent Support",
            "always_online": false
        }
    },
    "oauth_config": {
        "scopes": {
            "bot": [
                "channels:history",
                "chat:write",
                "groups:history",
                "groups:write"
            ]
        }
    },
    "settings": {
        "org_deploy_enabled": false,
        "socket_mode_enabled": false,
        "is_hosted": false,
        "token_rotation_enabled": false
    }
}
```

Paste it exactly as it is. The manifest is the same for every website and has no private information, so there is nothing to fill in. If you want a different app name in Slack, change both `"Fluent Support"` values. Keep everything else the same.

4. Under **Workspace**, select the workspace where you want ticket notifications. You can't change this later.
5. Click **Next**.

![Create from a manifest](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-create-from-manifest.webp)

On the **Review your app** screen, check that **What it can do in Slack** lists `channels:history`, `chat:write`, `groups:history` and `groups:write`. Then click **Create and Install**.

![Review your app](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-review-your-app.webp)

Slack asks you to allow the app to access your workspace. Check that the right workspace is selected and click **Allow**.

![Allow Fluent Support to access Slack](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-allow-app-access.webp)

Slack then shows a **Fluent Support is ready!** window with steps to install the Slack CLI. Those steps are for developers building their own apps, so skip them. Click **Go to App Settings**.

![Go to App Settings](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-app-ready-go-to-app-settings.webp)

## Step 2: Copy the Bot User OAuth Token

In your app settings, open **OAuth & Permissions** from the left sidebar. Under **OAuth Tokens**, find the **Bot User OAuth Token**. It starts with `xoxb-`. Click **Copy** and keep it for Step 4.

![Copy the Bot User OAuth Token](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-bot-user-oauth-token-copy.webp)

> [!WARNING]
> Keep your token private. Anyone with it can post messages as your app. Don't share it in screenshots, emails or support tickets.

## Step 3: Create a Channel and Add the App

Open your Slack workspace in the desktop app or at app.slack.com.

1. Next to **Channels**, click the **+** icon (**Create a channel**) and select **Create a new channel**.

![Create a channel](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-create-channel-button.webp)

2. Enter a name, for example `fs-tickets`, and click **Next**.

![Next button](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/threads-wpmanageninja-slack-name-1.webp)

3. Set the visibility to **Private** and create the channel.

![Private - Only specific people](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-create-channel-private.webp)

Next, add the app to the channel:

1. Click the channel name at the top to open its details.
2. Go to the **Agents and apps** tab.
3. Click **Add agents and apps**.

![Agents and apps tab](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-channel-agents-apps-tab.webp)

4. If Slack shows **Agents and apps may be able to access this channel's history**, keep **Add to** the channel selected and click **Continue**.

![Channel history notice](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-agents-apps-channel-history-warning.webp)

5. Click **+** next to **Fluent Support**.

![Suggestions list](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-add-agents-and-apps-suggestions.webp)

6. Click **Add**.

![Add Fluent Support to the channel](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-add-fluent-support-app-to-channel.webp)

Fluent Support now appears in the channel's **Agents and apps** tab.

Finally, open the **About** tab in the same window. Copy the **Channel ID** at the bottom. It starts with `C`. Note the channel name too.

![Copy the Channel ID](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-channel-id-copy.webp)

## Step 4: Configure Slack in Fluent Support

In WordPress, go to **Fluent Support** → **Settings** → **Notification Integrations** and open the **Slack** tab. Fill in the fields:

| Field | What to enter |
|---|---|
| **Slack Bot User OAuth Token** | The `xoxb-` token from Step 2 |
| **Slack Channel Name** | The channel name without `#`, for example `fs-tickets` |
| **Slack Channel ID** | The Channel ID from Step 3 |
| **Slack Signing Secret** | Optional. See [Signing Secret](#signing-secret-optional) below |

Then choose your options:

* **Enable Slack Notifications:** Required. Sends new tickets and customer replies to the channel.
* **Enable Ticket Assigned Notification:** Optional. Posts a message when a ticket is assigned.
* **Enable Reply Ticket From Slack:** Lets agents reply to tickets from Slack.

When you turn on **Enable Reply Ticket From Slack**, two more items appear:

* **A URL**, in the message "Please copy this URL … to verify your Event Subscriptions in Slack". Copy the whole URL. It may wrap onto two lines, but it is one URL. Copy it without spaces or line breaks.
* **Fallback Agent for reply from Slack thread:** The agent whose name is used for Slack replies from people who aren't linked to an agent. See Step 6.

Click **Save Settings**.

![Slack Integration Settings](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-notification-settings-save.webp)

::: info
For security, the **Slack Bot User OAuth Token** and **Slack Signing Secret** show as `********` after you save. Leave the `********` in place to keep the saved value when you change other settings. To replace it, enter the new value and save. To remove the Signing Secret, clear the field and save.
:::

![Slack settings with the token and signing secret masked](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-masked-credentials.webp)

### Signing Secret (Optional)

The **Slack Signing Secret** adds an extra layer of security. When it is set, Fluent Support checks that every incoming reply really comes from your Slack app, using HMAC-SHA256 verification.

To add the Signing Secret:

1. Go to the [Slack API](https://api.slack.com/) and open your app.
2. In the left sidebar, click **Basic Information**.
3. Scroll down to **App Credentials** and copy the **Signing Secret**.
4. Go back to Fluent Support → **Settings** → **Notification Integrations** → **Slack**.
5. Paste only the value into the **Slack Signing Secret** field. Don't add labels or spaces.
6. Click **Save Settings**.

![Slack Signing Secret field in Notification Integrations](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-signing-secret.webp)

After saving, send a test reply from a Slack ticket thread to confirm verification is working.

::: info
Adding the Signing Secret is optional. Existing Slack integrations without a Signing Secret continue to work. If you enter an incorrect value, Fluent Support rejects incoming Slack replies, so double-check what you paste.
:::

## Step 5: Turn On Replies With Event Subscriptions

Back at [Slack API: Your Apps](https://api.slack.com/apps), open your app and select **Event Subscriptions** from the left sidebar.

1. Turn on **Enable Events**.

![Enable events toggle](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-event-subscriptions-enable-events.webp)

2. Paste the URL from Step 4 into **Request URL**. Within a few seconds, Slack should show **Verified ✓**.
3. Expand **Subscribe to bot events**, click **Add Bot User Event**, and add `message.channels` and `message.groups`.
4. Click **Save Changes** at the bottom of the page.

![Request URL verified and bot events](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-event-subscriptions-verified.webp)

Leave **Delayed Events** turned off. If Slack shows a banner asking you to reinstall the app, click **reinstall** and then **Allow**. If no banner appears, you don't need to do anything else.

## Step 6: Link Agents to Their Slack Accounts

Add each agent's Slack member ID to their Fluent Support profile. This makes replies from Slack appear under the right name.

### Copy the member ID in Slack

Make sure you are in the same workspace where you installed the app. Member IDs differ between workspaces.

1. Click your profile picture and select **Profile**.
2. Click **⋮** and select **Copy member ID**. It starts with `U`.

![Copy member ID](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/slack-copy-member-id.webp)

### Add it in Fluent Support

1. Go to Fluent Support → **Settings** → **Support Staff**.
2. Click the **Edit** (pencil) icon next to the agent.

![Specific agent profile to connect slack](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/managing-tickets-using-slack-support-staff-edit-button-02.webp)

3. Paste the ID into **Slack User ID** and click **Update**.

![Slack User ID field](/images/integrations-channels/messaging-apps/managing-tickets-using-slack/managing-tickets-using-slack:support-staff-slack-user-id-03.webp)

Repeat this for every agent who will reply from Slack.

## Test Your Setup

1. Submit a test ticket.
2. Check that a message for the ticket appears in your Slack channel.
3. Hover over the message, click **Reply in thread**, and send a reply.
4. Open the ticket in Fluent Support. Your reply should appear as an agent response under your name.

> [!NOTE]
> Always reply in the thread of the ticket's message. Messages posted directly in the channel are not added to any ticket.

## Troubleshooting

### No notifications in Slack

* Check that **Enable Slack Notifications** is on and saved.
* Check that the Bot User OAuth Token is correct and complete.
* Make sure the app is in the channel's **Agents and apps** tab.

### Slack can't verify the Request URL

* Make sure your site is publicly reachable, not on a local address.
* Make sure **Enable Reply Ticket From Slack** is turned on and saved.
* Copy the URL again, with no spaces or line breaks.
* If you set a Signing Secret, make sure it matches the value in **Basic Information** exactly.

### Notifications arrive, but replies don't reach the ticket

* Reply in the thread, not in the channel.
* Check that the **Slack Channel ID** in Fluent Support matches the channel.
* In **Event Subscriptions**, confirm both bot events are listed and saved.

### Replies appear under the wrong agent

The sender's member ID isn't linked to an agent, so Fluent Support used the Fallback Agent. Add the right ID in [Step 6](#step-6-link-agents-to-their-slack-accounts). Copy it from the workspace where the app is installed.
