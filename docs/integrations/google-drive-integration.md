# Google Drive Integration


---

Integrating **Google** **Drive** with the **Fluent Support** plugin allows the synchronization of files between the two platforms. This article will guide you through integrating **Google** **Drive** with **Fluent** **Support**.

> **Pro feature:** Google Drive Integration is available in **Fluent Support Pro**.

## Google Drive Integration With Fluent Support 

To integrate Fluent Support with Google Drive, follow the steps with screenshots below —

## Access the Google Drive

Go to your **Fluent Support Dashboard**, open **Settings**, then select the **File Upload Integration** section from the left sidebar. There, find **Google Drive** and click the **Settings** (gear) icon.

![Accessing Google Google Drive](/images/integrations-channels/other/google-drive-integration/file-storage-settings.webp)

A pop-up will appear. Now, **copy** the **OAuth2 Redirect URL** displayed there for future use.

![Redirect URL Copy](/images/integrations-channels/other/google-drive-integration/copy-redirect-url.webp)

### **Accessing Google Cloud Console** 

First, go to the [**Google Cloud Console**](https://console.cloud.google.com/) and select **APIs & Services.**

![Accessing Google Cloud Console](/images/integrations-channels/other/google-drive-integration/welcome-google-cloud-console-scaled.webp)

### Creating New Project 

Now, click on the **My project** or **Select Project** option.

![Select Project](/images/integrations-channels/other/google-drive-integration/select-project-2.webp)

To get the API, create a new project by clicking the **New Project**.

Or, you can easily select any of your existing projects from the “**Select a Project”** dropdown list by clicking on the **Arrow** **Icon.**

![Select a Project](/images/integrations-channels/other/google-drive-integration/create-project-or-select-project-scaled-1.webp)

Give a name to your project (location is optional) and press the **CREATE** button.

![Creating New Project](/images/integrations-channels/other/google-drive-integration/create-button-scaled-1.webp)

### **Enabling Google Drive API** 

Click on **\+ Enable APIs and Services.**

![ENABLE APIS AND SERVICES](/images/integrations-channels/other/google-drive-integration/enable-apis-services-scaled-1.webp)

Select **Google Drive API**.

![Google Drive API](/images/integrations-channels/other/google-drive-integration/google-drive-api-scaled-1.webp)

Now, click on the **Enable** button to activate the Google Drive API.

![Active ENABLE button](/images/integrations-channels/other/google-drive-integration/enable-button-1.webp)

You will see the **Create Credentials** button, click on it.

![CREATE CREDENTIALS button](/images/integrations-channels/other/google-drive-integration/create-credintials-scaled-1.webp)

**Here, you will find five steps that you need to complete. These are** :

  * Credential Type
  * OAuth consent screen
  * Scopes
  * OAuth Client ID
  * Your Credentials.

  * In **Credential Type** select the **User Data** field and press the **Next** button.

![Credential Type](/images/integrations-channels/other/google-drive-integration/user-data-1.webp)

  * In the **OAuth Consent Screen** , give an App name, User support email, and Developer email. Once you are done, click the **Save and Continue** button.

![OAuth Consent Screen](/images/integrations-channels/other/google-drive-integration/oath-consent-screen-1.webp)

  * As **Scopes** is optional, you can skip it and go to the next step by clicking the **Save and Continue** button.

![Scopes](/images/integrations-channels/other/google-drive-integration/scopes-1.webp)

### Client ID and Client Secret

  * In **OAuth Client ID** ,

  – In the Application type select Web Application you can give any name here.  
  – In Authorized Javascript Origins give your domain name without the ‘/’ slash in the last.  
  – In the Authorized redirect URL paste the OAuth2 redirect URL

![OAuth Client ID](/images/integrations-channels/other/google-drive-integration/oath-client-id-1.webp)

Here, you will find the **Client ID** and you can copy. Now click on the **Done** button and the credential will be ready.

![Your Credentials](/images/integrations-channels/other/google-drive-integration/your-credentials-1.webp)

Now this page will come, go to the **Credentials** section and click on **Web Client 2** under OAuth 2.0 Client IDs.

![CREDENTIALS & Web Client 1](/images/integrations-channels/other/google-drive-integration/credentials-web-client-id-scaled-1.webp)

After that, the below page will come and you will find the **Client ID** and **Client Secret** here copy these things.

![Client ID and Client Secret](/images/integrations-channels/other/google-drive-integration/client-id-client-secret-scaled-1.webp)

Now, go to the **Audience** section and click the **Publish App** button.

![PUBLISH APP ](/images/integrations-channels/other/google-drive-integration/publish-app-scaled-1.webp)

### **Configure Fluent Support** 

Now, return to your **Fluent Support Dashboard > Settings > File Upload Integration** section from the left sidebar. Then, find **Google Drive** and click the **Settings** (gear) icon.

Now, **Paste** the **Client ID** & **Client Secret** here. Click on the **Connect to Google Drive** button.

![Connect to Google Drive ](/images/integrations-channels/other/google-drive-integration/configure-google-drive-settings-connect-google-drive-button-1.webp)

Now you have to choose an account for drive upload.

![Choose an account](/images/integrations-channels/other/google-drive-integration/choose-an-account-scaled-1.webp)

Click on **Continue** to complete the drive confirmation process.

![Continue to complete](/images/integrations-channels/other/google-drive-integration/continue-button-scaled-1.webp)

Click on the **Enable** button to end the integration process for Google Drive upload.

![Enable Google Drive](/images/integrations-channels/other/google-drive-integration/enable-button-final-step-1.webp)

### For Example 

Here, you can see that a file is uploaded with a ticket reply.

![Example of Uploaded file](/images/integrations-channels/other/google-drive-integration/uploaded-attached-file-with-ticket-reply-scaled-1.webp)

Now, you will find the uploaded file stored in your **Google Drive.**

![Preview of Stored File in Google Drive](/images/integrations-channels/other/google-drive-integration/stored-file-in-google-drive-scaled-1.webp)

::: info Your files stay private
Fluent Support does not share your Google Drive files with a public link. When an agent or customer opens an attachment, your site fetches the file from your Google Drive and delivers it, after checking that the person is allowed to see that ticket. To learn more, see [How Remote Files Are Handled](/file-upload-integrations#how-remote-files-are-handled).
:::

This is how you can integrate Google Drive with Fluent Support!  

---

