# Setup Customer Support Portal With Global Settings

The Customer Portal is intended for direct use by end-users where users can view & use the dashboard to submit tickets. This article will guide you to set up your **Customer Portal** with **Global Settings** in **Fluent Support**.

::: tip
Want your customers to use the portal on another website, such as your store, while the helpdesk runs on its own site? See [Remote Portal](/remote-portal) (Pro).
:::

## Accessing Global Settings

To find the **Global Settings** for setting up the portal, follow the steps below:

Go to **Settings** from your **Fluent Support Dashboard** and click on **Global Settings** from the left sidebar.

This will open the Global Settings page, where you can configure the portal page for your customers.

::: info
Always press the **Save Settings** button in the top right corner after finishing your customization to save your changes. Otherwise, changes will not appear in your Customer Portal.
:::


![Global Settings from Fluent Support Dashboard](/images/setup-configuration/customer-portal/customer-support-portal-setup/accessing-global-settings-1.webp)


## Set up Customer Support Portal

You will find the following options in **Global Settings** to configure your **Fluent Support Customer Portal**:

![Set up Customer Support Portal](/images/setup-configuration/customer-portal/customer-support-portal-setup/setup-global-settings-2.webp)

### Customer Portal Destination

The **Customer Portal Destination** controls where ticket links in email notifications redirect your customers. Choose the option that matches how your support portal is set up.

![Customer Portal destination options](/images/setup-configuration/customer-portal/customer-support-portal-setup/portal-destination-options.webp)

* **Default Portal Page** — Customers are sent to the Fluent Support portal page you configure in section A below. This is the default for most setups.
* **FluentCart Account Navigation** — Customers are redirected to the Fluent Support tab inside the FluentCart customer account area. Requires FluentCart to be active.
* **WooCommerce Account Navigation** — Customers are redirected to the Fluent Support tab inside the WooCommerce My Account page. Requires Fluent Support Pro and WooCommerce to be active. (Pro)
* **FluentCommunity Portal** — Customers are sent to your FluentCommunity space where Fluent Support is embedded. Requires FluentCommunity to be active. When selected, a copyable FluentCommunity Portal URL is shown — add that URL to your FluentCommunity navigation menu to complete the setup.

::: info
Only options compatible with your installed plugins are shown. FluentCart, WooCommerce, and FluentCommunity options appear only when those plugins are active on your site.
:::

After selecting a destination, click **Save Settings** before moving on.

### A. Portal Page 

In the ‘**Portal Page’** option, you can select the **Page** where you want to show the **Support Portal** for your customers to submit their tickets. This option is only relevant when **Customer Portal Destination** is set to **Default Portal Page**.

You can **select** your desired **page** in **two different ways** and these are shown in the **GIFs** below —

  * Select the desired page directly from the **Dropdown** option. Or, copy the **Shortcode** given just below the **Portal Page**.

![Select the desired page from the drop-down to show the support portal](/images/setup-configuration/customer-portal/customer-support-portal-setup/support-portal-page.webp)

  * And, paste it manually on your **Desired page**.

![Use the given Shortcode on desired page to show the support portal](/images/setup-configuration/customer-portal/customer-support-portal-setup/add-shortcode-drift-video-1.gif)

### B. Message for non-logged-in users 

In this option, you can customize certain texts for the users who have not logged in.

  * You will see a default message **(Please login or create an account to access the Customer Support Portal)** has been added which you can edit anytime according to your need.
  * Also, you can use different **Shortcodes** provided below to show different **Forms**.

To know the details of these below-mentioned **Shortcodes,** check this **[Documentation](/shortcodes).**

![Message for non-logged-in users](/images/setup-configuration/customer-portal/customer-support-portal-setup/message-for-non-logged-users-1.webp)

#### Allow customers to sign up

The portal's signup form follows your WordPress registration setting. Customers can create an account from the portal only when registration is open on your site:

1. Go to **Settings** > **General** in your WordPress dashboard.
2. Next to **Membership**, check **Anyone can register**.
3. Click **Save Changes**.

On a multisite network, use the network's registration setting instead (**Network Admin** > **Settings** > **Allow new registrations**, set to allow user accounts).

When registration is off, the portal shows no signup form or **Create an Account** link, even if a shortcode uses `show-signup=true`. The `[fluent_support_signup]` shortcode shows a short "User registration is not enabled on this site." message instead of the form.

::: info Using FluentAuth?
If the **FluentAuth** plugin (version 3.0 or later) is active, the portal uses FluentAuth's login, signup, and reset password forms in place of the built-in ones. Your **Custom Registration Form Field** settings and the redirect back to the portal still apply. The WordPress **Anyone can register** setting still controls whether signup is shown.

If you turned on Fluent Support's **Enable Two-Factor Authentication**, the built-in forms stay in place, unless FluentAuth's own login forms setting is on. When FluentAuth handles sign-in, set up two-factor authentication in FluentAuth instead.
:::

![WordPress Membership setting with Anyone can register](/images/setup-configuration/customer-portal/customer-support-portal-setup/anyone-can-register.webp)

#### Email verification before the portal opens

Before a customer sees their tickets, Fluent Support checks that the email on their account is really theirs. This stops someone from registering with another person's email and reading that person's tickets.

If the email isn't verified yet, the portal shows **Verify your email to open support** instead of the ticket list. The customer then:

1. Clicks **Send verification email**.
2. Opens the email and follows the link.

Setting a new password from the link in that email also verifies the address. Once verified, the portal opens as usual.

<!-- TODO screenshot: the Verify your email to open support screen in the portal; save to /images/setup-configuration/customer-portal/customer-support-portal-setup/verify-email-to-open-support.webp -->

> [!WARNING]
> Developers can turn this check off with the `fluent_support/require_email_verification` filter. Do this only if you are sure every new account is already email-verified. If your site logs people in right after signup without checking their email, anyone could read another customer's tickets.

### C. Disable Public Ticket Interaction 

Enabling ‘**Disable Public Ticket Interaction’** allows only logged-in users to reply to tickets. If you uncheck the option, users can reply to tickets without logging in using a signed URL.

![Disable Public Ticket Interaction](/images/setup-configuration/customer-portal/customer-support-portal-setup/disable-public-ticket-1.webp)

### D. Accepted File Types 

Fluent Support accepts photos, CSV, PDF/Docs, Zip, and JSON files. You can also set the maximum file size and number of files to upload.

To learn the details about file **Attachment Regulations** , read this **[Documentation](/attachment-regulation)**.

![Accepted File Types](/images/setup-configuration/customer-portal/customer-support-portal-setup/accepeted-file-type.webp)

### E. Delete all attachments on ticket close 

If you enable the ‘**Delete all attachments on ticket close’** option, it will automatically delete all attachments associated with a particular ticket when it is closed.

### F. Enable Fluent Summary in Admin Bar 

Enable the **‘Fluent Summary in Admin Bar’** option allows users to see a ticket summary from the top nav bar.

### G. Enable Draft Mode 

The **‘Enable Draft Mode’** allows agents to save responses automatically as drafts to avoid accidental ticket closures or reply to the ticket later.

### H. Customer Registration Form Field 

The ‘**Customer Registration Form Field’** allows agents to get the information in the customer registration form using the below-mentioned fields.

### I. Enable Two-Factor Authentication 

If you **enable** the **‘Enable Two-Factor Authentication’** option, this will require customers to enter a verification code sent to their email whenever they try to log in to the customer portal.

> [!TIP]
> Two-Factor Authentication protects portal **logins**. To stop bots from opening tickets in the first place, you can also protect the portal's **ticket creation form** with Google reCAPTCHA (v2 or v3). See the [Google reCAPTCHA Integration](/google-recaptcha-integration#protecting-the-ticket-creation-form) guide.

### J. Enable Keyboard Shortcuts 

Enabling the ‘**Enable Keyboard Shortcuts’** option allows agents to use keyboard shortcuts for faster actions.

### K. Agent Feedback Rating 

Enabling the ‘**Agent Feedback Rating’** option allows users to provide feedback on agent responses.

### L. Agent Time Tracking 

Enabling the ‘**Agent Time Rating’** option allows agents to set the amount of time a user needs to complete a ticket.

![Agent Time Tracking option](/images/setup-configuration/customer-portal/customer-support-portal-setup/customer-registartion-file-u.webp)

### M. Remove location and camera data from uploaded images

Photos often carry hidden details, such as the GPS location where they were taken and the camera used. Turn on the **‘Remove location and camera data from uploaded images’** option to strip this data (EXIF, XMP and IPTC) automatically.

It applies to images:

* uploaded to tickets,
* received by email, and
* used as profile pictures.

This option is on by default. Turn it off if you need to keep the original image data.

![Remove location and camera data from uploaded images option](/images/setup-configuration/customer-portal/customer-support-portal-setup/remove-image-metadata.webp)

> [!NOTE]
> Files attached through a form plugin keep their metadata.

### N. Date and Time Format

The **‘Date and Time Format’** option sets how dates and times appear for your agents and customers in the admin app, reports and the Customer Portal. Choose one:

* **WordPress:** Uses the language, date format and time format from **Settings** > **General** in WordPress. Reports also start the week on the day you set there.
* **Fluent Support:** Uses Fluent Support's own built-in format.

![Date and Time Format option](/images/setup-configuration/customer-portal/customer-support-portal-setup/date-and-time-format.webp)

Always press **Save Settings** after finishing all the customization in your **Global Settings** to save it. Otherwise, changes will not appear in your Customer Portal.

