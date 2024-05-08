## Prerequisites

In order to install the solution some prerequisites have to be met.

1. **An active Azure subscription** with the following resource providers enabled:

    * Microsoft.Storage
    * Microsoft.Automation

2. **A user account with an EXO mailbox.** The mailbox of this account will be used to send notification emails. The mailbox must be in the cloud in order to use it via MS Graph.

3. **Access to Power BI.** The report is expected to be published in the online service of Power BI, but it’ll probably also work in an on-premises server.

4. **An app registration**, used to connect to MS Graph and EXO via application permissions.

    **API Permissions**

    All permissions are **Application** permissions.
    > Remember to obtain admin consent for the permissions to work properly.

    API | Permission | Reason
    -|-|-
    MS Graph | Application.Read.All | Read application registrations and service principals
    MS Graph | User.Read.All | To be able to read application owners
    MS Graph | Mail.Send | Send email from the service account
    EXO Management | ManageAsApp | Read Application Access Policies from EXO

    ![app-registration-permissions](img/app-permissions.png)

    **Credentials**

    The app registration currently needs both a **secret** and a **certificate** to work.
    * The secret is used to authenticate against the MS Graph API.
    * The certificate is used to connect to EXO via CBA app-only authentication. It can be signed by your own CA, a public CA or even self-signed. In any case, you need to have both a `.pfx` (private+public keys) and a `.cer` file (public key). The public key will be uploaded into the app registration, and the private key will be imported into the Automation account.

        >If you need to create a self-signed certificate, you can use the helper script in the [utils folder](utils/create-cert.ps1).

    **Exchange Online Permissions**

    To be able to get information about EXO policies and to restrict the Mail.Send application permission, the app registration needs to be assigned either an Application Access Policy or EXO admin roles. Refer to the [EXO Permissions](exo-permissions.md) page to grant these permissions.

## Azure resources

Right now, Azure resources have to be deployed manually but an ARM template will be published to ease the setup.

### Resource group

First of all, create a resource group to create the rest of the resources in it.

### Storage account

Create a Storage account. This storage account doesn't need to have anything special, defaults are usually OK. It will be accessed by the Automation account and Power BI, so mind the networking configuration for possible connection errors.

Once created, write down:

* The name of the account.
* One of the Access keys.

### Automation account

Feel free to create a classic automation account or a newer automation account that uses runtime environments. In either case, the following needs to be set up.

#### Modules

The following modules need to be available in PowerShell 7.2. All of them are available via the modules gallery.

* Az.Resources
* Az.Accounts
* Az.Storage
* AzTable
* ExchangeOnlineManagement

#### Runbooks

Azure Automation runbooks automate crunching the data and sending email notifications. Several runbooks exists:

Runbook | Type | Schedule| Description
-|-|-|-
directory-sync.ps1 | PowerShell 7.2 | Daily | Get data from MS Graph
exo-policies.ps1 | PowerShell 7.2 | Daily | Get data from EXO
email-notifications.ps1 | PowerShell 7.2 | Daily | Send email notifications of expiring notifications

> The schedule of the data gathering runbooks can be adjusted as needed, but the `email-notifications.ps1` runbook expects to be run daily to work properly.

#### Credentials

Name | User name | Password | Description
-|-|-|-
AppReg | Application ID | App secret | This is the app registration used to connect to MS Graph. Part of the prerequisites.

#### Certificates

Name | Description
-|-
EXOCertificate | Upload the `.pfx` file (public + private key). It is used to connect to EXO, associated with the app registration. Part of the prerequisites.

#### Variables

The following variables need to be created:

Variable | Type | Example value | Description
-|-|-|-
ExpirationDays | Integer | 30 | Number of days in the future to look for expiring credentials
NotificationEmailBody | String | Body of the notification email | Expected to be HTML. Check [email content](notifications.md#email-content) for the format.
NotificationEmailDefaultAddress | String | An email address | Email address to send notifications to if the app does not have an owner
NotificationEmailSendAs | String | An email address | Email address of the account used to send email from
NotificationEmailSubject | String | Expiring credential notification | Subject of the notification email
NotificationEmailUseDefault | Boolean | True/False | Wether to send or not an email to the default address if the app does not have an owner
Organization | String | contoso.onmicrosoft.com | The primary domain of the tenant
ResourceGroup | String | entraid-apps-report | Name of the resource group where the Azure resources live
StorageAccountName | String | entraidappsreport | Name of the storage account
Subscription | String | 00000000-0000-0000-0000-000000000000 | Azure Subscription's ID
TenantId | String | 00000000-0000-0000-0000-000000000000 | Tenant's ID

## Power BI report

> **Important!** All the runbooks must have run at least once before connecting the report. The tables in the storage account will be created the first time the runbooks start.

The template is available in the `reports` folder. It is a Power BI template with parameters so your experience setting it up may vary depending on how you open the file.

* Double clicking on the file from the file explorer will show a dialog asking for the storage account name. Use the same name as above.
* Opening the file from Power BI. No popup will show, but you may see an error. Use the *Transform Data* > *Edit parameters* menu to change the storage account name parameter.

Once you change the parameter use the *Apply changes* option that will be available in the yellow notice to connect to the storage account.

> If this is the first time that you use the storage account with Power BI, then Power BI will ask for a key to authenticate the connection. Use one of the storage account Access keys here. You can find it in the Azure portal > Your storage account > *Security + networking* > *Access keys* > Copy the **Key**, not the Connection string.

After loading the data, the report should show some data. Publish it and explore it.

Review the [report documentation](Power-BI-Report.md) for more information of what is available.
