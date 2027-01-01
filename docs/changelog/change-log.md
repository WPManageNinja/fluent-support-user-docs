# Changelog

Stay updated with the latest improvements, new features, bug fixes, and performance enhancements in Fluent Support.

## Fluent Support v2.5.3

*Released on Dec 30, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added reply as another agent, also through MCP, with a new permission. Your team still sees who sent it
• Added an Add Image button in ticket editors. Images are saved with the ticket, not in the Media Library
• Added a check in File Storage Settings that shows if your server blocks direct access to ticket files, with an nginx rule to add
• Added a setting for the largest email attachment. The ticket names each file that was too large to save (Pro)
• Added the WP-CLI command wp fluent_support secure_files, which gives old email attachments random names
```

```markdown [🚀 Improvements]
• Freshdesk migration handles failed tickets and rate limits, and imports all replies and images
• Ticket activity always names who did it, and new activity shows without a reload
• Only agents with Manage Overall Settings can add, edit or delete Agent Groups
• Slack, Telegram, Discord and Twilio credentials are masked on the settings screen (Pro)
• Incoming Webhook ignores Cc and extra sender fields, and no longer returns customer details (Pro)
• Agents reply from WhatsApp only with the number saved on their profile (Pro)
• Images in customer messages load faster, straight from your web server when it allows that
• Attachments open in the browser only when they are images, PDF, text, audio or video. Other files download
• The ticket link and private customer smartcodes are safer in agent and workflow replies
• Ticket lists show email addresses only to agents who can access private data
• The Manage Workflows and Manage Overall Settings permissions have tooltips that explain what they include
• Merging tickets through MCP needs the same permissions as on the ticket screen
• Agents can save only the listed choices of a custom field (Pro)
• Cc addresses on a draft reply join the ticket when the draft is sent
• FluentCRM sync fills only the empty fields of an existing contact
• Customer Portal search and sorting use only the fields the customer can see
• The WordPress personal data export leaves out your team's priority, tags and hidden tickets
```

```markdown [🐞 Bug fixes]
• Fixed tickets being created with a priority you do not offer
• Fixed creating a ticket when the agent has no access to the default inbox
• Fixed customer reply emails printing raw smartcodes on unassigned tickets
• Fixed a refused Telegram save replacing your working settings (Pro)
• Fixed form submissions with an upload URL failing when Fluent Forms Pro is not active
• Fixed pasted images that stopped loading after an edit, in drafts or in bulk replies
• Fixed pasted images being removed from a saved reply draft after 2 hours
• Fixed a copied image being lost when the first message was deleted
• Fixed the Split Ticket form showing the text of the message split before
• Fixed Telegram replies going to the wrong ticket when the customer's text had a # number (Pro)
• Fixed draft FluentCommunity courses showing in the course custom field (Pro)
• Fixed the AI activity log showing the wrong agent
• Fixed login and signup not going to the redirect address you set
• Hardened several areas through ongoing audits
```

:::

::: warning Check these after you update
* **Incoming Webhook (Pro):** It now accepts only the fields listed on its settings screen, plus attachments. The response returns only the type, message and IDs. See [Accepted Fields](/incoming-webhook#accepted-fields).
* **WhatsApp replies (Pro):** The Fallback Agent setting is removed. Add each agent's WhatsApp number to their profile, or their replies are not accepted. See [Managing Tickets Using WhatsApp](/whatsapp-integration-via-twilio).
* **Ticket files:** Open **Settings > File Upload Integrations** to see if your server blocks direct access to ticket files. See [Block Direct Access to Ticket Files](/file-upload-integrations#block-direct-access-to-ticket-files).
* **Smartcodes in replies:** The ticket link now asks for a login, and private customer fields stay empty. Email templates work as before. See [Smartcodes in Agent Replies](/customize-email-notifications#smartcodes-in-agent-replies).
* **REST API:** To create or split a ticket, or change its customer, by customer ID, the user needs access to that customer. Fields the plugin sets itself, such as the ticket number and status, are ignored.
* **Agent smartcodes in emails:** They now show only the agent's name, email, title, photo and signature. See [Agent Smartcodes](/customize-email-notifications#agent-smartcodes).
* **Agent Groups:** Only agents with the **Manage Overall Settings** permission can add, edit or delete groups. See [Agent Groups](/agent-group).
:::

## Fluent Support v2.5.2

*Released on Dec 10, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added a Date and Time Format setting, so the admin app and reports use your WordPress date format, language and week start
• Added dashboard summary and product tiles that open their ticket lists, with an info tip on each tile
• Added Personal Reports and My Performance counts (New, Closed, Open, Waiting) that open the matching tickets
• Added a Product filter on the Saved Replies page
• Added a verified email requirement before the Customer Portal opens (turn off with the fluent_support/require_email_verification filter)
• Added a setting to turn off image metadata stripping
```

```markdown [🚀 Improvements]
• Customer Portal dates use one language and follow the site date format
• Admin tooltips wrap and stay inside the screen
```

```markdown [🐞 Bug fixes]
• Fixed the Personal Reports crash and the Ticket Overview layout on narrow screens
• Fixed the "Cannot declare class Parsedown" warning when another plugin loads Parsedown
• Fixed emails that repeat an open ticket's body being dropped by email piping (Pro)
• Fixed Discord and Slack notifications to show customer text as typed and stay within platform limits (Pro)
• Fixed WhatsApp replies containing [close] so they now close the ticket (Pro)
• Improved security through ongoing audits and hardening
```

:::

## Fluent Support v2.5.1

*Released on Nov 20, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added creating support tickets from FluentCommunity posts and comments
• Added logging a ticket that starts with an internal note, hidden from the customer until the first reply
• Added PDF and Markdown attachment preview
• Added metric tooltips and average first response in Reports
• Added one-URL MCP connect with FluentHub
```

```markdown [🚀 Improvements]
• Reply and Notes share one composer, so your text stays when you switch
• Redesigned the ticket list toolbar, filters and bulk action bar
• Clearer Live/Snapshot selector in Reports
```

```markdown [🐞 Bug fixes]
• Fixed Agent Performance counts and imported ticket times
• Fixed FluentCRM and Fluent Forms ticket actions to respect blocked customers
• Fixed several Pro integration issues (ticket tags, email piping, chat, FluentCommunity)
• Improved security through ongoing audits and hardening
```

:::

## Fluent Support v2.5.0

*Released on Nov 2, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added Scheduled Replies: send a reply later, then edit, send now or cancel it (Pro)
• Added System Admin Tools: Cron Job Monitor, Database Health and Data Cleanup
• Added a workflow editor that shows each workflow as a flow of steps, with a run log (Pro)
• Added the option for site admins to edit customer messages and remove sensitive data
• Added Text/Markdown (.txt, .md) attachments
• Added a notice when Fluent Support and Pro versions don't match
```

```markdown [🚀 Improvements]
• Email replies keep the ticket status, like portal replies (Pro)
```

```markdown [🐞 Bug fixes]
• Fixed report charts dropping the last day, and some counts being off
• Fixed Help Scout, Freshdesk and Zendesk migrations shifting afternoon times by 12 hours
• Fixed timesheet filters and mailbox restrictions (Pro)
• Fixed several workflow conditions and actions (Pro)
• Fixed bulk replies losing formatting and links
• Fixed emailed replies with only an attachment being rejected (Pro)
• Fixed UI and Dark Mode issues
• Improved security through ongoing audits and hardening
```

:::

## Fluent Support v2.4.7

*Released on Oct 23, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added ticket list sidebar views with live counts: My Work, Needs Attention, Priority, Status, Saved Filters, and Tags
• Added switching ticket views and jumping to the next or previous ticket from inside a single ticket
• Added a redesigned Customers list and profile, with smart search (#id, city:, tickets:>2, status:blocked), sorting, a column toggle, and bulk block or unblock
• Added S3-compatible storage (DigitalOcean Spaces, Wasabi, Backblaze B2, MinIO) alongside Amazon S3 and Cloudflare R2 (Pro)
• Added a "Default" AI model option that always follows the recommended model
• Added ticket views to MCP, so connected AI agents can work from the same queues as your team
```

```markdown [🚀 Improvements]
• Dark Mode reworked across the entire plugin, with a new palette, theme-aware icons, and readable contrast everywhere
• The ticket list, single ticket view, and the rest of the admin now fit phones and tablets
• Customer Portal ticket list redesigned as a lighter, mobile-friendly list, with clear empty states and a way back
• The Customer Portal block preview in the editor now matches the front-end portal
• Remote storage keeps Dropbox and Google Drive files private, deletes remote files in the background, and keeps old files working after connection changes
• Email attachments from remote storage are delivered reliably, with 30-day links for files over the size limit
• AI model lists updated to the current Claude, OpenAI, and Gemini models
• AI reply drafts are shorter, focus on the latest message, and use the customer's language (Pro)
• Ticket activity shows as compact one-line rows, and automatic or workflow closes read as system events
```

```markdown [🐞 Bug fixes]
• Fixed HTML-only piped emails showing raw markup instead of formatted content (Pro)
• Fixed Greek and other special characters being saved as entity text in piped emails
• Fixed reply editor issues with saved drafts and attachments
• Fixed Customer Portal dark mode and the ticket list flashing while loading
```

:::

## Fluent Support v2.4.5

*Released on Oct 09, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added Remote Portal (Pro) — serve the Customer Portal on your main site, connected with a one-time key
• Added workflow triggers On Ticket Reopened, On Agent Response, On Agent Assigned, and On Customer Feedback, plus Ticket Tags, Ticket Source, Agent Priority, and Feedback conditions (Pro)
• Added auto-reply, bounce, and automated mail handling to email piping, with a loop guard and reply threading by signed email references (Pro)
• Added bulk actions to change priority or product, reopen tickets, and remove tags
• Added ticket view keyboard shortcuts for next ticket, previous ticket, and close ticket
• Added a Ticket Stats sidebar widget
• Added an advanced filter for ticket source
• Added a "Waiting for your reply" badge in the Customer Portal
• Added inbox From name options: the inbox name, the replying agent, or a custom template
• Added MCP tools to edit, delete, and publish draft replies, reply to tickets in bulk, and guard against duplicate replies
```

```markdown [🚀 Improvements]
• An agent reply is held for review when the customer wrote again while it was being typed
• Agent signatures now come from the {{agent.signature}} smartcode in your inbox email templates
• Customer Portal signup follows the WordPress "Anyone can register" setting and uses FluentAuth forms when available
• Agent-initiated tickets now read like an email from the agent
• New bulk action bar on the ticket list, with grouped actions and searchable options
• Keyboard shortcuts now work on Windows and Linux with Ctrl, and no longer fire while you type in a field
• Faster dashboard, agent list, and ticket view; all dates now use your site's time zone
• Collapsible settings sidebar and wider translation coverage across the admin and portal
```

```markdown [🐞 Bug fixes]
• Fixed approved drafts being sent as the approver instead of their author
• Fixed importers calculating reply, first response, and close times incorrectly
• Fixed activity log cleanup deleting every log when retention was set to 0
• Fixed auto-close without a response skipping close emails and workflows (Pro)
• Fixed Dropbox and Google Drive uploads failing after a token refresh (Pro)
• Fixed security through ongoing audits and hardening
```

:::

## Fluent Support v2.4.0

*Released on Sep 15, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added Advanced Reports suite (Pro) — Ticket Overview, Agent Performance, Product Insight, Business Boxes, and Activity reports with date-range filters and comparison charts
• Added AI Ticket Audit report (Pro) — audit tickets with OpenAI, Gemini, or Anthropic and filter results by mood
• Added Historical Snapshots for Advanced Reports (Pro) — data captured every 6 hours, with a Live / Snapshot comparison selector
• Added growth metrics and activity grid in Agent Performance, plus product interaction counts in Product Insight (Pro)
• Added Google reCAPTCHA (v2 and v3) for the Customer Portal ticket form
• Added Date Range custom field type (Pro) — one field for start and end dates
• Added Category (Post) filter for Knowledge Base article suggestions (Pro)
• Added email change verification in the Customer Portal — customers confirm a changed account email via a signed verification link, and any unlinked customer record already collecting tickets at that address is merged
• Added fluent_support/merging_customer_records action so add-ons can move their own data when two customer records merge
```

```markdown [🚀 Improvements]
• Keyboard-accessible ticket rows and responsive report tables, charts, and toolbars
• Product dropdowns are alphabetized and searchable; fallback agent is now a searchable dropdown
• Half-hourly background tasks now run through Action Scheduler and reconcile automatically
• Per-agent report metrics use grouped queries instead of one query per agent, and mailbox restrictions are resolved once per request
• Consistent input and select heights in the admin UI; scoped date-range picker styles
• Report stat numbers now use thousand separators
• Translation coverage for admin strings — theme modes, ticket sidebar, report tabs, date shortcuts, workflow list, and more
• (MCP) Silent close option for the close-ticket tool
```

```markdown [🐞 Bug fixes]
• Fixed product filter on the ticket list — cleared filters, filter routing, and per-product ticket counts
• Fixed Business Boxes report showing waiting tickets from the wrong mailbox
• Fixed two-factor and login expiry parsed as UTC, expiring early on non-UTC sites
• Fixed literal backslashes being stripped from ticket and reply content, including piped emails (Pro)
• Fixed duplicate Cc line on the first message of a ticket thread
• Fixed agent-initiated outreach email showing the internal log message instead of the agent's reply for {{ticket.content}}
• Fixed long ticket titles overflowing instead of wrapping on the ticket view, plus ticket title typography
• Fixed inline attachments without a placeholder not being visible in the ticket thread (Pro)
• Fixed ticket category ordering and stale category IDs in custom field options (Pro)
• Fixed security through ongoing audits and hardening
```

:::

## Fluent Support v2.3.2

*Released on Aug 19, 2026*

::: code-group

```markdown [🚀 Improvements]
• Added compatibility with WordPress 7.1
• Updated the Gemini model list in AI Model Setup
```

```markdown [🐞 Bug fixes]
• Fixed security through ongoing audits and hardening
• Fixed missing FluentBoards documentation URL in Integration Statuses
```

:::

## Fluent Support v2.3.1

*Released on Jul 15, 2026*

::: code-group

```markdown [🐞 Bug fixes]
• Fixed security through ongoing audits and hardening
• Fixed low-contrast text and input fields in the "Generate Responses with AI" popover when using dark mode
```

:::

## Fluent Support v2.3.0

*Released on Jul 13, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added MCP (Model Context Protocol) support — AI clients such as Claude, Cursor, and Codex can now read and manage tickets, post replies, search customers, and retrieve team context using WordPress Application Passwords; requires the free FluentHub plugin
• Added multi-provider AI support — choose between OpenAI, Google Gemini, and Anthropic Claude as your AI provider from a single settings screen
• Added native Easy Digital Downloads workflow conditions — route tickets automatically based on EDD purchase history, product variations, and active license status (requires EDD Software Licensing for license checks)
• Added EDD custom field types — agents can add EDD Products and EDD Orders dropdown fields to ticket submission forms
• Added native FluentCart workflow conditions — route tickets automatically based on FluentCart purchase history, product variations, and active license status (requires FluentCart Pro for license checks)
• Added Support Expiry gate — restrict ticket creation and replies for customers with expired licenses using FluentCRM tags; replaces the previous built-in EDD/FluentCart gate
• Added Load More pagination to the Previous Conversations sidebar widget
• Added FluentBooking to the Integration Statuses page
```

```markdown [🚀 Improvements]
• Workflow conditions list now includes Agent Group and Bookmarks condition types
• AI Setup page now supports selecting the AI provider and model from a unified settings screen
```

```markdown [🐞 Bug fixes]
• Fixed AI response rendering to display formatted markdown correctly in ticket conversations
```

:::

## Fluent Support v2.2.1

*Released on May 23, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added Grid view layout for the ticket list
```

```markdown [🚀 Improvements]
• Unified and improved dynamic support menu UI structure
```

```markdown [🐞 Bug fixes]
• Fixed issue with time tracking where working minutes were showing as null
```

```markdown [🔒 Security]
• Hardened ticket ID resolution in Customer Portal policy
```

:::

## Fluent Support v2.2.0

*Released on May 20, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added Internal Notifications — agents now receive real-time in-app notifications for @mentions, ticket assignments and reassignments, customer replies, ticket close/reopen events, and Workflow triggers; fully configurable per event category with a self-notification toggle
• Added FluentBooking integration — insert available time slots from ticket replies, view upcoming meetings in the ticket sidebar, and log scheduled-meeting notes automatically
• Added Public Ticket Numbers with optional prefix support — configurable serial numbers appear in email notifications, the ticket UI, and the Customer Portal; admins can set a minimum ticket number and a global prefix
• Added FluentCommunity as a Customer Portal destination — embed Fluent Support inside a FluentCommunity space so ticket links in email notifications redirect customers there
• Added Signing Secret support for Slack webhooks — enter your Slack App's Signing Secret in Fluent Support settings for HMAC-SHA256 verification of incoming Slack replies
• Added automatic Signing Secret for Telegram webhooks — Fluent Support now registers a secret token when setting up the Telegram webhook for improved security
```

```markdown [🚀 Improvements]
• Improved Customer Portal destination setting — choose where ticket links in email notifications redirect: Default Portal Page, WooCommerce My Account, or FluentCommunity
• Improved attachment handling for agent-created ticket emails and pasted inline images
• Improved dark mode visibility for filters, switches, radio controls, tables, and reply controls
• Refined the ticket reply composer UI for a smoother and more intuitive reply-writing experience
```

```markdown [🐞 Bug fixes]
• Fixed Customer Portal not immediately reflecting ticket status changes applied by a Workflow action (e.g., auto-close on customer reply)
• Fixed Fluent Support admin font (Inter) leaking into WordPress admin chrome outside Fluent Support pages
• Fixed dark mode toggle switch colors in Global Settings
• Fixed Global Settings page design inconsistencies
• Fixed shortcode attribute not normalizing to lowercase
```

:::

## Fluent Support v2.1.2

*Released on April 20, 2026*

::: code-group

```markdown [✨ Newly Added]
• Enabled attachments for ticket emails, including Agent-created tickets and Agent-initiated tickets
```

```markdown [🚀 Improvements]
• Simplified image upload flow: the Create/Reply button now appears only after the upload is complete
• Improved dark mode UI consistency by enhancing blocked status warning visibility, fixing Reply/Close button state styling, and improving icon contrast with standardized dropdown icon styling
```

```markdown [🐞 Bug fixes]
• Fixed an issue where alpha-admin.css was loading on all admin pages when the ticket summary feature was enabled
• Fixed inaccurate Personal Report metrics; all ticket closures and replies are now correctly counted regardless of assignment
• Fixed admin UI styling to properly align the Fluent Support canvas within the admin interface
• Prevented duplicate shortcode copy notifications in settings
```

:::

## Fluent Support v2.1.1

*Released on April 10, 2026*

::: code-group

```markdown [🐞 Bug fixes]
• Fixed an issue where the global ticket summary was not rendering outside Fluent Support pages
• Fixed Slack notification sending issue (Pro)
• Fixed activity log staff filter dropdown collapsing issue
```

:::

## Fluent Support v2.1.0

*Released on April 09, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added Agent Groups to organize support teams and enable smart ticket distribution
• Added Agent Signature option for support agents
• Added Agent-Initiated Tickets (agents can create tickets on behalf of customers)
• Added new email template for Agent-Initiated Tickets
• Added file upload integration with Cloudflare R2 and Amazon S3 (Pro)
• Added Dynamic Sidebar Widgets system (hook-based, supports PHP and Vue components)
• Added fluent_support/should_send_notification filter to control notification delivery across channels
```

```markdown [🚀 Improvements]
• Improved overall security
• Optimized database queries for better performance
```

```markdown [🐞 Bug fixes]
• Fixed Fluent Boards integration action availability in free version when plugin is active
• Fixed portal signup visibility issue when using shortcode attribute
• Fixed "Close Ticket Silently" not suppressing email notifications
• Fixed incorrect syncing of customer status with FluentCRM
• Fixed advanced filter deletion issue in tickets list
• Fixed theme mode toggle visibility issue
• Fixed untranslated strings in advanced filter options
```

:::

## Fluent Support v2.0.6

*Released on March 05, 2026*

::: code-group

```markdown [✨ Newly Added]
• Zendesk migration improvement to collect archived tickets and resume previous migrations
```

```markdown [🚀 Improvements]
• Updated Core PHP framework
```

```markdown [🐞 Bug fixes]
• Fixed Onboarding dark mode design issue
• Fixed Bulk option checkbox now visible by default
• Fixed Ticket list not updating after bulk actions
• Fixed File upload limit validation issue after deleting previously uploaded files
• Fixed WordPress admin bar overlapping Fluent Support menu
• Fixed Agent reply count in reports incorrectly including internal notes
• Fixed Error when navigating directly to a ticket URL due to window.history.state being null
```

:::

## Fluent Support v2.0.5

*Released on March 02, 2026*

::: code-group

```markdown [✨ Newly Added]
• Admin Dashboard Dark Mode
• Support for OpenAI GPT-5.2 & GPT-5.2 Chat models
• View Tickets (Read Only) permission
```

```markdown [🚀 Improvements]
• Faster ticket list loading
• Optimized large-scale Zendesk migration
```

```markdown [🐞 Bug fixes]
• Fixed Draft Reply permission issue
• Fixed Attachment links during ticket merge
• Fixed Ticket content unordered list formatting
• Fixed Integration settings save button visibility
• Fixed "Waiting Since" tooltip date display
• Fixed Saved Replies left menu link
• Fixed Login page styling issue
• Fixed Date range picker responsive layout
```

:::

## Fluent Support v2.0.2

*Released on February 09, 2026*

::: code-group

```markdown [🐞 Bug fixes]
• Fixed an issue where current ticket watchers were not displaying in the ticket list
• Fixed an issue where ticket merging could fail from the ticket view page
• Fixed an issue where reCAPTCHA settings were not saving properly
• Fixed a responsiveness issue with the bulk actions bar in the ticket list
• Fixed issues related to ticket migration
• Fixed a customer profile update issue by treating customer IP fields as strings
• Fixed a styling issue with the Ticket Merge dialog buttons
```

:::

## Fluent Support v2.0.1

*Released on February 06, 2026*

::: code-group

```markdown [🚀 Improvements]
• Improved onboarding completion UI and post-onboarding navigation
• Improved sanitization and validation handling
```

```markdown [🐞 Bug fixes]
• Fixed Saved Replies modal showing stale content when editing
```

:::

## Fluent Support v2.0.0

*Released on February 05, 2026*

::: code-group

```markdown [✨ Newly Added]
• Complete admin interface redesign with a modern layout
• Full RTL (Right-to-Left) language support across the interface
• Revamped menu structure with dropdowns for better organization
• Responsive hamburger menus for Main Menu, Settings, and Reports
• Drag & Drop Image Upload for tickets
• Ticket List Display Settings: manage layout and element visibility directly from the Display Settings icon
• Compact Ticket List Layout for faster scanning and higher information density
• Keyboard Shortcuts: Enable via Plugin Settings → Global Settings → Enable Keyboard Shortcuts. Click "Keyboard Shortcuts" to view all available commands
• Added Reports Stats API for product/business-specific insights
```

```markdown [🚀 Improvements]
• Fully mobile-responsive experience across all modules
• Improved Frontend Support Portal responsiveness and theme compatibility
• Refactored Customer Portal SCSS variables for easier dark mode implementation
• Updated core PHP framework; resolved PHP 8.4 compatibility issues
• Improved input sanitization and validation
• Migrated components to Options API and refactored Vue components for better performance
• Prevented unnecessary API calls in Reports module
• Separated personal reports from agent performance reports
• Selected date range persists when switching report tabs
```

```markdown [🐞 Bug fixes]
• Resolved issue where pressing Enter caused page reload instead of submitting forms
• Fixed Block Editor styles not applying correctly on Customer Portal
• Fixed WordPress 6.9 admin text editor toolbar compatibility issues
• Fixed database table error when Activity Log feature was disabled
• Fixed auto password generation issue for new users with empty password fields
```

:::

## Fluent Support v1.10.5

*Released on November 28, 2025*

::: code-group

```markdown [🔒 Security]
• Fixed an access control bypass in the customer portal caused by improper validation of the intended_ticket_hash parameter
• Added sanitize_sql_orderby() to prevent unsafe or invalid values in sorting queries
```

```markdown [🐞 Bug fixes]
• Fix product_id filter to require array in whereIn, preventing potential errors when a non-array value is provided
```

:::

## Fluent Support v1.10.4

*Released on November 21, 2025*

::: code-group

```markdown [🐞 Bug fixes]
• Issue with attachments not showing from third-party storage
```

```markdown [🚀 Improvements]
• License Server updated
```

:::

## Fluent Support v1.10.3

*Released on November 17, 2025*

::: code-group

```markdown [🐞 Bug fixes]
• Issues affecting public ticket and attachment visibility
```

:::

## Fluent Support v1.10.2

*Released on November 6, 2025*

::: code-group

```markdown [🐞 Bug fixes]
• Guideline Issues
```

:::

## Fluent Support v1.10.1

*Released on October 31, 2025*

::: code-group

```markdown [✨ Newly Added]
• Prevent Direct Access to Plugin Files
• GitHub Public repo link in the readme file
```

```markdown [🚀 Improvements]
• Libraries updated
```

```markdown [🐞 Bug fixes]
• Text Domain Issues
```

:::

## Fluent Support v1.10.0

*Released on October 23, 2025*

::: code-group

```markdown [✨ Newly Added]
• Fluent Cart product purchase widget in the ticket sidebar
• Fluent Cart product and order options in custom fields
• Workflow trigger based on Fluent Cart product and order from custom fields
• Option to integrate the customer portal into the Fluent Cart customer dashboard
• Multi-select option for product filtering in tickets
```

```markdown [🚀 Improvements]
• Refined plugin performance for increased speed and efficiency
```

:::

## Fluent Support v1.9.2

*Released on August 20, 2025*

::: code-group

```markdown [✨ Newly Added]
• Product assignment to tickets in Workflow Actions
• Support for custom field data in Outgoing Webhooks
```

```markdown [🚀 Improvements]
• Click-to-copy shortcode functionality on the Global Settings page
• Smart code selection dropdown in Email Settings with click-to-insert functionality in WP Editor
• Dash icon updated
```

```markdown [🐞 Bug fixes]
• CSRF issue fixed on Report Export – nonce verification
• Error during AI activity log cleanup
```

:::

## Fluent Support v1.9.1

*Released on July 15, 2025*

::: code-group

```markdown [🚀 Improvements]
• After selecting the portal page, it now displays the page name along with the page ID
• Enhanced data validation when creating a customer through the "Create Ticket on Behalf of Customer" module
• Added a filter to control the display of bottom borders in email templates
```

```markdown [🐞 Bug fixes]
• Custom field "required" validation not working under certain conditions
• Start date does not display correctly in the Paid Memberships Pro widget
• Design conflict with the Blocksy theme in the customer portal
• Translation issues across various modules
• Agents unable to edit additional data fields
• Custom fields do not render properly in the admin portal when creating a ticket on behalf of a customer
• Selected product displayed as ID instead of name in view ticket module
• Change customer option showed only the current customer ID instead of the full list
• Workflow didn't work when Fluent Community plugin was inactive
• Attachment access issue on symlinked servers using realpath
```

:::

## Fluent Support v1.9.0

*Released on May 28, 2025*

::: code-group

```markdown [✨ Newly Added]
• Integration with Fluent Community (Pro)
• Informational replies on admin ticket responses
• Help Scout, Freshdesk & Zendesk Ticket Migration Now Available in Free Version
```

```markdown [🚀 Improvements]
• Internal note functionality now works for closed tickets
• Responses in closed tickets can now be edited
```

```markdown [🐞 Bug fixes]
• Error message shown for the Priority field when the Product is required in the customer portal
• Fatal error triggered by the Share Essentials weekly cron job
• Customer responses not displaying in agent response stats within agent reports
• Incorrect ticket response count shown in today's stats
• Broken media upload CSS in the page editor caused by the [ fluent_support_admin_portal ] shortcode
• "Waiting For Reply" filter not working in advanced filtering
• Responsive issues in the Agent Portal
```

:::

## Fluent Support v1.8.8

*Released on April 22, 2025*

::: code-group

```markdown [🐞 Bug fixes]
• Ticket status was not displaying correctly on the ticket view page in the customer portal
• File types, quantity limits, and file sizes were not displaying correctly in the customer portal
• Missing translations in the customer portal
• Changes to ticket form configurations were not reflecting in the customer portal
• Removed unnecessary API call on the customer portal page
• Custom field not updating correctly via REST API
• Issue with Fluent Form and Fluent CRM integration
• Issues with updating actions in the workflow
• Issue with conflicting forms in the customer portal's registration and password reset process
```

:::

## Fluent Support v1.8.7

*Released on March 20, 2025*

::: code-group

```markdown [🚀 Improvements]
• Enhanced and refined the Customer Portal UI/UX
• New block editor for the updated Customer Portal layout
• Resume options for incomplete Freshdesk ticket migrations
```

```markdown [🐞 Bug fixes]
• Images pasted directly are deleted after some time
• Unable to edit customers with no name in the customer list
• Attachment issue when creating a ticket from Fluent Forms
• Issue with unchecking agent permissions
• Missing option to delete custom fields during creation
• Creating an action in a workflow also creates a duplicate action
• Advanced filter does not work when a multi-select option is selected
• Unable to assign users to a new business box if the current one is restricted to agents
• Product not displaying in WooCommerce widget
• Conditional logic for custom fields not working properly when creating a ticket from the admin portal
• Direct copy-paste of images was not functioning properly in multisite
```

:::

## Fluent Support v1.8.6

*Released on February 28, 2025*

::: code-group

```markdown [🚀 Improvements]
• Textdomain Consistency: Standardized all translation string textdomains across the plugin for better internationalization support
• Enhanced Security: Implemented proper data escaping and improve overall plugin security
• Media Protection: Reinforced security measures for attachment uploads by restricting direct access to image directories and implementing proper file path validation
```

:::

## Fluent Support v1.8.5

*Released on December 26, 2024*

::: code-group

```markdown [✨ Newly Added]
• Agent Time Tracking (Pro)
• Saved search (Pro)
• Keyboard Shortcuts
```

```markdown [🐞 Bug fixes]
• Issue where the Customer Portal's rich text editor reverted to a basic editor upon reload
• Recaptcha functionality issue in the Customer Portal
• WorkFlow action sequence title issue
• Issue where embedded content appeared in preformatted form in the reply message after reloading
• Compatibility issue with the Sequential Order Plugin
• 404 error page not showing when an incorrect ticket number is entered in the ticket view URL
• Error message displaying when the Customer Portal loads
• Notes within a closed ticket becoming non-editable
• Restricted agents being incorrectly assigned to a mailbox through the ticket dashboard's bulk action feature
• Email verification message translation and verification message hooks not functioning properly
```

:::

## Fluent Support v1.8.4

*Released on September 27, 2024*

::: code-group

```markdown [🐞 Bug fixes]
• Hotfix: Fixed issue with Activity logs cleanup
```

:::

## Fluent Support v1.8.2

*Released on September 25, 2024*

::: code-group

```markdown [✨ Newly Added]
• Workflow action sequence (Pro)
• Direct paste image in WP Editor
```

```markdown [🐞 Bug fixes]
• Required sign not visible for product options marked as required during ticket creation
• Reply button toggle option not working in the admin portal
• Issue with the route URL on the All Tickets page
• Filter not refreshing in the Customer Portal after clicking the (❌) icon in the search field
• OpenAI routing issue resolved
• CSS issue related to ticket filter theme in the Customer Portal
• Responsive issue on the view ticket page
• After importing tickets from another SaaS platform, the agent is imported but not synchronized with the system
```

:::

## Fluent Support v1.8.1

*Released on September 10, 2024*

::: code-group

```markdown [🐞 Bug fixes]
• Email verification vulnerability issue in signup
• Customer portal ticket fetching vulnerability issue
```

:::

## Fluent Support v1.8.0

*Released on August 15, 2024*

::: code-group

```markdown [✨ Newly Added]
• OpenAI integration
• Filters in the customer portal
• Email verification in the signup
• Two-factor authentication
• Ticket Preview on Side Pane
```

```markdown [🐞 Bug fixes]
• Freshdesk Ticket Migration Issue
• Response message saving error in auto-close setting
• Data existing issue in "Create Customer Form"
• Shortcode Paste Issue
• Permission error in "Delete Tickets"
• Issue with email condition in the workflow trigger
```

:::

## Fluent Support v1.7.90

*Released on May 28, 2024*

::: code-group

```markdown [✨ Newly Added]
• Activity Trends by Time of Day (Pro)
• Integration with Fluent Boards (Pro)
• Integrations Logs
• Upload ticket attachments to their respective ticket folders in Google Drive, organized accordingly (Pro)
• Duplicate or clone workflows (Pro)
• Required option in product field (Pro)
```

```markdown [🐞 Bug fixes]
• If the site language is not set to English, the workflow always defaults to manual mode
• Inbox identifier css issue in all tickets table
• If anyone choose View dashboard and draft_reply then it will not show any tickets
• Freshdesk ticket migration issue
• Zendesk ticket migration issue
• Clicking the "Import Tickets" button in the ticket migration module opens multiple modals simultaneously
• Issue with Bookmark
• When the file name is too long, the file will not upload during ticket creation or in responses
• If a restriction is applied to a specific business box, it still appears on the dashboard
• MemberPress integration to show separate lists for recurring and non-recurring subscriptions
• The WooCommerce widget is not shown on the 'View Customer' page
```

:::

## Fluent Support v1.7.80

*Released on April 3, 2024*

::: code-group

```markdown [✨ Newly Added]
• Restrict business boxes for specific agents
• Ticket search feature in customer portal
• MemberPress Integration
• Option to resume the migration process for the last incomplete ticket in Helpscout (Pro)
• Display the exact time of ticket or response creation upon hovering over it in the admin portal
```

```markdown [🐞 Bug fixes]
• Attachment download issue in email piping
• BetterDocs integration issue
• Agent Only field isn't displaying into the ticket
• Draft Reply approve button issue with attachment
• There is an issue with exporting the agent report time
• The Gravatar image link is causing a PHP 8.2 deprecated issue
• The issue with the "Enable Reply from Telegram" button in Telegram
• The Auto Close Settings are not saving
• Helpscout ticket migration issue
• When responding to emails in German, create a new ticket instead of replying
```

:::

## Fluent Support v1.7.72

*Released on January 10, 2024*

::: code-group

```markdown [🐞 Bug fixes]
• Notification integration settings issue
• Displaying an incorrect assigned agent name
• Links open in same tab issue
• Telegram reply issue
• Required functionality is not working in the conditional field
• Ticket status issue
```

:::

## Fluent Support v1.7.7

*Released on December 13, 2023*

::: code-group

```markdown [✨ Newly Added]
• Trigger Fluent CRM automation within workflow (Pro)
• Agent feedback in ticket response (Pro)
• Agent permission for save response as draft
• New shortcode for agent title signature in the inbox settings
• Custom registration field using hooks
```

```markdown [🐞 Bug fixes]
• Agent can assign ticket without permission
• The time duration displayed for ticket creation and response creation is inconsistent
• Open a new thread in email for every response created
• Translation issue
• MySQL orderby security issue
```

:::

## Fluent Support v1.7.6

*Released on November 7, 2023*

::: code-group

```markdown [🚀 Improvements]
• File Upload
• UI
```

:::

## Fluent Support v1.7.5

*Released on November 1, 2023*

::: code-group

```markdown [🐞 Bug fixes]
• Update and delete customer profile issue
• Reset avatar issue for customer and agent
• Ticket ID not included in outgoing webhook
• Update and delete issue in saved reply
• Ticket ID not included in outgoing webhook (Pro)
• Update and delete issue in saved reply (Pro)
• Time difference issue in saved reply (Pro)
```

:::

## Fluent Support v1.7.4

*Released on October 31, 2023*

::: code-group

```markdown [✨ Newly Added]
• Gutenberg block editor support for customer portal
• Option to set additional fields in register form
• Agent assigns permission for support staff
```

```markdown [🚀 Improvements]
• Ticket ordering in the customer portal
• Implemented 404 page for invalid ticket id
```

```markdown [🐞 Bug fixes]
• Added a few missing translations
• "not contain" condition does not work in the workflow
• Ticket delete button is only shown in the Pro version
• Freshdesk migrator issue fixing
• File upload and view issue for 3rd party
```

:::

## Fluent Support v1.7.3

*Released on August 23, 2023*

::: code-group

```markdown [✨ Newly Added]
• Option to delete ticket from inside view ticket
• Re-design permission page
• Report by Product (Pro)
• Report by Business Inbox (Pro)
• Support RTL email template
```

```markdown [🐞 Bug fixes]
• Hide agent performance report from dashboard if the user doesn't have permission
• Tickets page – search not working in some case
• Issue in Customer Fields required with conditions (Pro)
• Save as draft in reply ticket not working
• Manage Customer – upload avatar for customer not working
• Add media button is not working for wp-editor
• Attachment not working from email for 3rd party (Pro)
• The issues in inner sidebar while route changing
```

:::

## Fluent Support v1.7.2

*Released on July 17, 2023*

::: code-group

```markdown [🐞 Bug fixes]
• Create ticket issue for required fields
• Edit button in draft mode
• Add cc or Discard cc button not showing
```

:::

## Fluent Support v1.7.1

*Released on July 15, 2023*

::: code-group

```markdown [🐞 Bug fixes]
• File Attachment view issue
• Remove error_log for debugging
```

:::

## Fluent Support v1.7.0

*Released on July 14, 2023*

::: code-group

```markdown [✨ Newly Added]
• Effortless draft mode and auto save functionality
• Option to set maximum file upload limit
• Option to set dedicated business box for webhook (Pro)
• Option to set as default business box
• Option to set business box in the customer portal shortcode
• Option to upload file in the ticket create form
• Business box added in the workflow action and condition list (Pro)
• Option to merge multiple tickets at the same time
• Summary by agent report on the dashboard
• Email CC support (Pro)
• Support file attachment upload in third party (Google Drive and Dropbox) (Pro)
• Zendesk migrator (Pro)
```

```markdown [🚀 Improvements]
• More improvements
```

```markdown [🐞 Bug fixes]
• Exception handled in route issue
• Edit reply issue
• Workflow action ordering issue (Pro)
• Custom field required in conditional form (Pro)
• Conditional form rendering issue (Pro)
• Ticket create using API endpoint (Pro)
• Freshdesk migrator issue (Pro)
```

:::

## Fluent Support v1.6.9

*Released on March 16, 2023*

::: code-group

```markdown [✨ Newly Added]
• Google reCAPTCHA support
• Custom field required or optional (Pro)
• Custom field in the workflow condition (Pro)
• Saved replies templates in auto ticket close module (Pro)
• Saved replies templates in the workflow (Pro)
```

```markdown [🚀 Improvements]
• More improvements
```

```markdown [🐞 Bug fixes]
• Fluent CRM widget missing issue (Pro)
• Ticket merge popup issue (Pro)
• Delete action of manual workflow (Pro)
```

:::

## Fluent Support v1.6.8

*Released on February 14, 2023*

::: code-group

```markdown [✨ Newly Added]
• Notify user when agent create a ticket on behalf of them
• Migrate Tickets from Freshdesk (Pro)
• Toggle to stop auto close bookmarked tickets (Pro)
```

```markdown [🐞 Bug fixes]
• Custom fields issues while creating ticket from Fluent Forms
• Issue with Shortcode
• Issue on ticket close
• Issue with telegram reply (Pro)
• Support staff not assigned to ticket via workflow (Pro)
• Frontend agent portal issues (Pro)
• More Bug Fixes and Improvements
```

:::

## Fluent Support v1.6.7

*Released on November 24, 2022*

::: code-group

```markdown [✨ Newly Added]
• Dynamic Dashboard
• Agent assigned to Activity
• Export Agent Summary Report (Pro)
• JS HelpDesk Importer
• Help Scout Ticket Migrator (Pro)
```

```markdown [🚀 Improvements]
• WooCommerce purchase history design
```

```markdown [🐞 Bug fixes]
• Manual Workflow bug fixing
• Attachment does not send on the first response
• Block user's ticket not blocking issue
• Filters not staying in place
```

:::

## Fluent Support v1.6.6

*Released on October 19, 2022*

::: code-group

```markdown [✨ Newly Added]
• Activity Log Filters
• Active Tickets for Products
• Waiting Tickets stat on the Dashboard
• Hourly Reports for tickets activity
• New Trigger – Ticket Closed on Automation (Pro)
• Close Ticket Silently (without triggering emails)
• Migrate Tickets from Awesome Support
• Migrate Tickets from SupportCandy
```

```markdown [🐞 Bug fixes]
• Improvements of a few minor UI issues
```

:::

## Fluent Support v1.6.5

*Released on August 24, 2022*

::: code-group

```markdown [✨ Newly Added]
• Auto Close Ticket Module based on ticket inactivity days (Pro)
```

```markdown [🚀 Improvements]
• Saved Replies [you can add more replies] (Pro)
• Styling Improvements
```

```markdown [🐞 Bug fixes]
• A few minor issues on integrations
```

:::

## Fluent Support v1.6.2

*Released on August 22, 2022*

::: code-group

```markdown [✨ Newly Added]
• Auto Linking linkable contents
```

```markdown [🚀 Improvements]
• Create new ticket flow improved from the agent side
```

```markdown [🐞 Bug fixes]
• A few minor bugs regarding data sanitizations
• Saved Replies issues
• All external links are will open in a new tab
```

:::

## Fluent Support v1.6.1

*Released on August 19, 2022*

::: code-group

```markdown [✨ Newly Added]
• Ticket create action in FluentCRM
• FluentCRM list on ticket sidebar
• Fluent Support ticket summary in WP Dashboard toolbar
• Fluent Support summary WP Dashboard Widget
• Shortcode support in the workflow (Pro)
• LearnPress integration (Pro)
• Split reply to a new ticket (Pro)
• License status in EDD widget (Pro)
• Agent portal in frontend (Pro)
• Ticket closing feature from Slack and Telegram (Pro)
• Adding or removing ticket bookmark from the workflow (Pro)
```

```markdown [🚀 Improvements]
• Security
• Code Base
• Security (Pro)
• Code Base (Pro)
```

```markdown [🐞 Bug fixes]
• Customer ticket creation page disappear on page reload
• Email box setup issue on translated sites (Pro)
• WooCommerce customer guest purchase not displaying in WooCommerce widget (Pro)
```

:::

## Fluent Support v1.5.7

*Released on July 7, 2022*

::: code-group

```markdown [✨ Newly Added]
• Customer Logout Feature
• Customer Password Reset Feature
• Global Customer Searching on Ticket Creation on Behalf of Customer (Pro)
• Template for Ticket Creation on Behalf of Customer (Pro)
• Avatar Reset Feature
```

```markdown [🚀 Improvements]
• Code Base
```

```markdown [🐞 Bug fixes]
• WooCommerce Order Total Issue (Pro)
• Text Encoding Issue on Email Piping (Pro)
```

:::

## Fluent Support v1.5.6

*Released on May 26, 2022*

::: code-group

```markdown [✨ Newly Added]
• Ticket Merge System (Pro)
• Ticket Watcher System (Pro)
• Mailbox Check in Workflow (Pro)
• FluentCRM List & Tag Check in Workflow (Pro)
• FluentCRM List & Tag Attach & Detach in Workflow (Pro)
```

```markdown [🚀 Improvements]
• Code Base
```

```markdown [🐞 Bug fixes]
• Image alignment issue in email template
• Editor issue inside a modal popup
• Customer avatar doesn't display in the customer portal
• Customer WP Profile Update doesn't Reflect in Fluent Support Customer Profile
• WooCommerce Multi Currency Issue (Pro)
• WooCommerce Draft Product Display in Custom Fields (Pro)
```

:::

## Fluent Support v1.5.5

*Released on March 2, 2022*

::: code-group

```markdown [✨ Newly Added]
• GDPR compliance and WordPress Data-Export API
• Today's stats of tickets
• Attachment support in the email notification
• Ticket moving feature from one mailbox to another
• Whatsapp integration via Twilio (Pro)
• Outgoing Webhook Integration in the workflow (Pro)
• Agents report filtering by a specific agent (Pro)
• Today's stats of tickets (Pro)
• Send notification to 3rd party integrated notification system on agent assign (Pro)
• Ticket moving feature from one mailbox to another (Pro)
```

```markdown [🐞 Bug fixes]
• Conflict while creating a ticket from agent-end in some specific servers
• Ticket created email notification not sending when creating a ticket via incoming webhook (Pro)
```

:::

## Fluent Support v1.5.4

*Released on January 19, 2022*

::: code-group

```markdown [✨ Newly Added]
• Email notification on ticket assign
• Ticket priority selection in Fluent Forms integration
• Customer profile picture changing the option in agent area
• Customer registration on ticket creation from agent area
• WordPress user registration on ticket creation from agent area
• Plugin PHP API
• Ticket customer changing option from the agent dashboard
• Missing translations
• Ticket advanced filtering (Pro)
• Custom fields on Telegram integration (Pro)
• Incoming Webhook (Pro)
• Missing translations (Pro)
```

```markdown [🚀 Improvements]
• Authentication Improvements
```

```markdown [🐞 Bug fixes]
• Attachment issue
• Email notification not sent to the customer when an agent replies to a ticket
• Issues related to email piping (Pro)
• Email footer not sending to email notification (Pro)
• Discord Notification issues (Pro)
• Custom fields not saving when creating a ticket from the agent dashboard (Pro)
```

:::

## Fluent Support v1.5.3

*Released on November 22, 2021*

::: code-group

```markdown [✨ Newly Added]
• Support for Non-Latin chars
• Customer Delete Feature
```

```markdown [🐞 Bug fixes]
• Preview text issue
```

:::

## Fluent Support v1.5.2

*Released on November 17, 2021*

::: code-group

```markdown [🐞 Bug fixes]
• File upload bug issue
• Ticket priority display issue
```

:::

## Fluent Support v1.5.1

*Released on November 16, 2021*

::: code-group

```markdown [🐞 Bug fixes]
• Registration shortcode
```

:::

## Fluent Support v1.5.0

*Released on November 16, 2021*

::: code-group

```markdown [✨ Newly Added]
• The final release for the public launch
```

```markdown [🚀 Improvements]
• Save notifications
• Enforcing hook names convention
```

:::

## Fluent Support v1.4.6

*Released on November 15, 2021*

::: code-group

```markdown [✨ Newly Added]
• Signup and Login Form
• Fully Translation Ready
```

```markdown [🚀 Improvements]
• UI & UX Improvements
```

:::

## Fluent Support v1.4.2

*Released on November 14, 2021*

::: code-group

```markdown [🚀 Improvements]
• UI Improvements
```

```markdown [🐞 Bug fixes]
• Data Syncing Issue
```

:::

## Fluent Support v1.4.1

*Released on November 13, 2021*

::: code-group

```markdown [✨ Newly Added]
• Deep integration with FluentCRM
```

```markdown [🚀 Improvements]
• UI Improvements
```

```markdown [🐞 Bug fixes]
• Remove Fluent Forms Dependencies
```

:::

## Fluent Support v1.4.0

*Released on November 12, 2021*

::: code-group

```markdown [🎉 Initial Release]
• Hello World!
• The first release of Fluent Support is here!
```

:::
