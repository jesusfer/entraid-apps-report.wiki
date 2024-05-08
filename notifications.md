# Email notifications

The solution can send email notifications to an application owner when a credential is close to its expiration date.

In many organizations, the person responsible for an application is not the owner in the directory and may not even be able to renew the credential themselves.

For these cases, the solution will look for owners in the notes section of a service principal. The notes section is a free text section where any text can be written. The runbook looks for an email address in the notes, matching the following regular expression: `(owner|propietario)[=:]([\w@.-_]+)`. This regexp is used in the `directory-sync.ps1` runbook.

The runbook `email-notifications.ps1` should be scheduled to run every day and will send two expiration notifications: 30 and 15 days before a credential expires (secret or certificate).

## Email content

TODO

## Setup

The runbook uses a service principal to send email notification when a credential is close to expiration. The email is sent from a service account that must have an inbox in Exchange Online so that it can be used via Microsoft Graph.

This service principal is also used to crawl EXO Application Access policies.

The app registration/service principal needs to be created before granting permissions to send emails as the notification service account.

The steps are:
1. Create an app registration. Use the Entra ID portal or your preferred way to do it.
2. Assign the following permissions to the app in the API Permissions section:
    - Office 365 Exchange Online > Application > Exchange.ManageAsApp

    >Note: a new app will have by default the delegated Graph User.Read permission. This permission is not needed.
3. Generate a self-signed certificate for the app registration. Use the [helper script](/utils/create-cert.ps1) to create one if needed.
4. Add the certificate as a credential of the app registration. Use the `*.cer` file generated in the previous step.
5. Assign roles to the application using EXO PowerShell so it has permissions to send emails and crawl application access policies.

Docs: [Official docs](https://learn.microsoft.com/en-us/powershell/exchange/app-only-auth-powershell-v2?view=exchange-ps)

There are two options to grant the required permissions in EXO:

1. (Recommended) Assign Roles directly to the service principal with a custom Management Scope
2. (Deprecated) Application Access Policies

## Connect to EXO

```PowerShell
$tenant = "example.onmicrosoft.com"
Connect-ExchangeOnline -Organization $tenant -Verbose -ShowBanner:$false
```

## Assign Roles directly to the service principal

1. Create a Management Scope to limit the mailboxes the service principal will have access to to send the email notification.

    >This scope will one have one member, the service account.

    Docs:
    - [New-ManagementScope](https://learn.microsoft.com/en-us/powershell/module/exchange/new-managementscope?view=exchange-ps)
    - [Recipient filter properties](https://learn.microsoft.com/en-us/powershell/exchange/recipientfilter-properties?view=exchange-ps)

    ```PowerShell
    $sendMailAs = "apps.notifications@example.onmicrosoft.com"
    $scope = New-ManagementScope -Name "Entra ID Apps Report SendMail" -RecipientRestrictionFilter "UserPrincipalName -eq '$sendMailAs'"
    $scope
    ```

4. Register the service principal in EXO

    ```PowerShell
    $appId = "a9332347-d082-491e-8e91-1ff05afe770e"
    $objectId = "a6850a62-2313-4a38-b9f2-66a1c073163e"
    New-ServicePrincipal -AppId $appId -DisplayName "SP for Entra ID Apps Report"
    ```

5. Assign roles to the service principal

    Docs:
    - https://learn.microsoft.com/en-us/powershell/module/exchange/new-managementroleassignment?view=exchange-ps

    Required permission|Reason
    -|-
    Application Mail.Send|To be able to send the notification email as the service account.
    View-only Configuration|To be able to gather current Application Access Policies information

    ```PowerShell
    New-ManagementRoleAssignment -App $appId -CustomResourceScope $scope.Name -Role "Application Mail.Send"
    New-ManagementRoleAssignment -App $appId -Role "View-only Configuration"
    ```

6. Test the new permissions
    ```PowerShell
    Test-ServicePrincipalAuthorization -Identity $appId -Resource $sendMailAs
    Test-ServicePrincipalAuthorization -Identity $appId -Resource "admin@example.onmicrosoft.com"
    ```

>**Important!**<br/>
Changes to app permissions are subject to cache maintenance that varies between 30 minutes and 2 hours depending on the app's recent usage. When testing configurations, the test command bypasses this cache. An app with no inbound calls to APIs will have its cache reset in 30 minutes, whereas an actively used app will keep its cache alive for up to 2 hours.



## Using a Role Group
```PowerShell
New-RoleGroup -Name "Entra ID Report" -Roles "Application Mail.Send","View-only Configuration" -CustomRecipientWriteScope $scope
$sp = Get-ServicePrincipal $objectId
Add-RoleGroupMember -Identity "Entra ID Report" -Member $sp.Identity
```
