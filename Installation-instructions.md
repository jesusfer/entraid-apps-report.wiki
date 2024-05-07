## Prerequisites

In order to install the solution some prerequisites have to be met.

1. Have an active Azure subscription with the following resource providers enabled:

* Storage account
* Automation account

2. An app registration used to connect to MS Graph and EXO via application permissions.

**API Permissions**

All permissions are **Application** permissions.

API | Permission | Reason
-|-|-
MS Graph | Application.Read.All | Read application registrations and service principals
MS Graph | | 
MS Graph | Mail.Send | Send email from the service account
EXO Management | ManageAsApp | Read Apolo Access Policies from EXO

**Credentials**

The app registration currently needs both a secret and a certificate to work. The secret is used to authenticate against the MS Graph API. The certificate is used to connect to EXO via CBA app-only authentication.

##Azure resources

Right now, Azure resources have to be deployed manually but an ARM template will be published to ease the setup.

1. Create an automation account.

Write down:
* The name of the account
* One of the Access Keys

2. Create an Azure Automation account.

The following variables need to be created:

Variable | Type | Example value | Description
-|-|-|-

## Power BI report
## Configuration variables
