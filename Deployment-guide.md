**Prerequisites**

To begin, you will need:  
 - An Azure subscription where you can create the following kinds of resources:
 - App service 
 - App service plan
 - Azure storage account
 - Bot channels registration
 - Application Insights
 - Azure search service
 - A copy of the Share Now app GitHub [repo](https://github.com/OfficeDev/microsoft-teams-apps-sharenow)
 
## Step 1: Register Azure Active Directory applications
 - Open the Azure Active Directory panel in the Azure portal. If you are not in the correct tenant, click "Switch directory" to switch to the correct tenant. (For instruction on creating a tenant, see Access the portal and create a tenant.)
 - Open the App registrations panel.
 - In the App registrations panel, click New registration.
 - Fill in the required fields and create the app registration.
 	- Name your application - if you are following the template for a default deployment, we recommend "Share Now".
 	- Select the Supported account type as Accounts in any organizational directory.
	[[/Images/RegistrationPage.PNG|[Registration page]]
 - Click Register.
 - Once it is created, Azure displays the Overview page for the app.
	- Record the Application (client) ID value. You will use this value later as the Client ID when you register your Microsoft Azure Active Directory application with your bot.
	- Also, record the Directory (tenant) ID value. You will also use this to register this application with your bot.
[[/Images/OverviewPage.PNG|Overview page]]
 - In the navigation pane, click Certificates & secrets to create a secret for your application.
 - Under Client secrets, click New client secret.
 - Add a description to identify this secret from others you might need to create for this app, such as bot login.
 - Set Expires to Never.
 - Click Add.
 - Before leaving this page, record the secret. You will use this value later as the Client secret when you register your Microsoft Azure Active Directory application with your bot.
You now have an application registered in Microsoft Azure Active Directory.


- In the navigation pane, click Authentication to set authentication.
	- Click on Add a platform and select web.
		
		[[https://github.com/OfficeDev/microsoft-teams-apps-growyourskills/wiki/Images/Add_Platform.png|Add Platform]]

	- Set redirect URL: https://{Appname}.azurefd.net/signin-simple-end
	- Click on configure.

- On the same page select Access tokens and ID tokens in implicit grant.
- Supported account type: Accounts in any organizational directory (Any Azure AD directory - Multitenant)
	[[/Images/Authentication.PNG|Authentication]]
- Click Save.


- In the navigation pane, click Expose an API to add Application Id URL and Scopes.
	- Application Id Url : api://{Appname}.azurefd.net/{ClientId}
	- For Example :(api://sharenow.azurefd.net/da0d070d-7573-450d-a25f-ebe764b83e3a)
	[[/Images/Expose_API.PNG|Expose API]]
	- Add scope: 
		- Scope name : access_as_user
		- Who can consent? : Admins and users
	[[/Images/access_as_user.PNG|Add Scope]]

	- Add client application:
		- Client id 1 (use as is): 5e3ce6c0-2b1f-4285-8d4b-75ee78787346
		- client id 2 (use as is): 1fec8e78-bce4-4aaf-ab1b-5451cc387264
	[[/Images/Client_Application.PNG|Client Application]]

- In the navigation pane, click API permissions to open the API permissions panel. It is a best practice to explicitly set the API permissions for the app.
	- Click Add permission to show the Request API permissions pane.
	- Select Microsoft APIs and Microsoft Graph.
	- Choose Delegated permissions and make sure the permissions you need are selected. Share Now bot requires these permissions.
		- openid
		- offline_access
		- User.Read
	- Click on 'Grant admin consent' button

## Step 2: Deploy to your Azure subscription

 1. Click on the "Deploy to Azure" button below.

    [![Deploy to Azure](https://camo.githubusercontent.com/8305b5cc13691600fbda2c857999c4153bee5e43/68747470733a2f2f617a7572656465706c6f792e6e65742f6465706c6f79627574746f6e2e706e67)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FOfficeDev%2Fmicrosoft-teams-apps-sharenow%2Fmaster%2FDeployment%2Fazuredeploy.json)

 2. When prompted, log in to your Azure subscription.

 3. Azure will create a "Custom deployment" based on the ARM template and ask you to fill in the template parameters.

 4. Select a subscription and resource group.
	 - We recommend creating a new resource group.
	 - The resource group location MUST be in a datacenter that supports: Application Insights; Storage Account. For an up-to-date list, click [here](https://azure.microsoft.com/en-us/global-infrastructure/services/?products=functions,cognitive-services,search,monitor), and select a region where the following services are available:
	 - Application Insights
	 - Azure storage account

 5. Enter a "Base Resource Name", which the template uses to generate names for the other resources.
	 - The app service name [Base Resource Name] must be available. For example, if you select Share Now as the base name, the name ShareNow must be available (not taken); otherwise, the deployment will fail with a Conflict error.
	 - Remember the base resource name that you selected. We will need it later.

 6. Fill in the various IDs in the template:

    a. **Bot client ID**: The application (client) ID of the Microsoft Teams bot app

    b. **Bot client secret**: The client secret of the Microsoft Teams bot app

	c. **App Display Name**: Name of bot used throughout application.

	d. **Manifest Id**: This needs to be same as manifest Id provided in manifest.json file inside Manifest folder.

    e. **Tenant ID**: The tenant ID above
        
Make sure that the values are copied as-is, with no extra spaces. The template checks that GUIDs are exactly 36 characters.


7. If you wish to change the app name, description, and icon from the defaults, modify the corresponding template parameters.
8. Agree to the Azure terms and conditions by clicking on the check box "I agree to the terms and conditions stated above" located at the bottom of the page.
9. Click on "Purchase" to start the deployment.
10. Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It can take more than 10 minutes for the deployment to finish.
11. Once the deployment has finished, you would be directed to a page that has the following fields:
- BotId - This is the Microsoft Application ID for the Share Now.
- AppDomain - This is the base domain for the Share Now.

## Step 3: Create the Teams app package

Create Teams app package:
1. Open the Manifest\manifest.json file in a text editor.
2. Change the placeholder fields in the manifest to values appropriate for your organization.
    - developer.name ([What's this?](https://docs.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema#developer))
    - developer.websiteUrl
    - developer.privacyUrl
    - developer.termsOfUseUrl
3. Manifest Id which is placed just below 'Version' needs to be same as one used while deployment.
4. Replace <botId> placeholder to your Azure Active Directory application's ID from above. This is the same GUID that you entered in the template under "Bot Client ID".
5. Replace all <appDomain> placeholders to AzureFD url created during deployment. (e.g. https://sharenow.azurefd.net)
6. Replace <ApplicationIdURI> with application Id url created in expose an API page in step 1.
5. In the "validDomains" section, replace the <appDomain> with your bot App Service's domain. This will be [BaseResourceName].azurefd.net. For example if you chose "sharenow" as the base name, change the placeholder to sharenow.azurefd.net.
[[/Images/manifest.PNG|Manifest]]

6. Create a ZIP package with the manifest.json,color.png, and outline.png. The two image files are the icons for your app in Teams.
- Name this package sharenow.zip.
- Make sure that the 3 files are the _top level_ of the ZIP package, with no nested folders.

**Step 4: Run the apps in Microsoft Teams**
1. If your tenant has sideloading apps enabled, you can install your app by following the instructions [here](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#load-your-package-into-teams)
2. You can also upload it to your tenant's app catalog, so that it can be available for everyone in your tenant to install. See [here](https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams)
3. Install the end-user app (the sharenow-enduser.zip package) to your users.
# Troubleshooting
Please see our [Troubleshooting](https://github.com/OfficeDev/microsoft-teams-apps-sharenow/wiki/Troubleshooting) page.