## Prerequisites

In order to install the solution some prerequisites have to be met.

1. An active Azure subscription with the following resource providers enabled:

* Storage account
* Automation account

2. A user account with an EXO mailbox. The mailbox of this account will be used to send notification emails. The mailbox must be in the cloud in order to use it via MS Graph.

3. Access to Power BI. The report is expected to be published in the online service of Power BI, but it’ll probably also work in an on-premises server.

4. An app registration, used to connect to MS Graph and EXO via application permissions.

**API Permissions**

All permissions are **Application** permissions.

API | Permission | Reason
-|-|-
MS Graph | Application.Read.All | Read application registrations and service principals
MS Graph | | 
MS Graph | Mail.Send | Send email from the service account
EXO Management | ManageAsApp | Read Apolo Access Policies from EXO

**Credentials**

The app registration currently needs both a **secret** and a **certificate** to work. The secret is used to authenticate against the MS Graph API. The certificate is used to connect to EXO via CBA app-only authentication.

**Exchange Online Permissions**

To be able to get information about EXO policies and to restrict the Mail.Send application permission, the app registration needs to be assigned either an Application Access Policy or EXO admin roles. Refer to the [EXO Permissions](exo-permissions) page to grant these permissions.

##Azure resources

Right now, Azure resources have to be deployed manually but an ARM template will be published to ease the setup.

1. Create a Storage account.

Write down:
* The name of the account
* One of the Access Keys

2. Create an Automation account.

Feel free to create a classic automation account or a newer automation account that uses runtime environments. In either case, the following needs to be set up.

**Modules**

The following modules need to be available to when using PowerShell 7.2.

* Az.Accounts
* Az.Storage
* Az.
* AzTable
* ExchangeOnlineManagement

**Runbooks**
**Credentials**
**Variables**
The following variables need to be created:

Variable | Type | Example value | Description
-|-|-|-

## Power BI report
## Configuration variables
