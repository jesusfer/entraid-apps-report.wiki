>These instructions don't try to be a replacement from the official docs and are here just for reference. Official docs will probably be always more up-to-date than this document.

## Introduction

The runbook uses a service principal to send email notification when a credential is close to expiration. The email is sent from a service account that must have an inbox in Exchange Online so that it can be used via Microsoft Graph.

This service principal is also used to crawl EXO Application Access policies.

The app registration/service principal needs to be created before granting permissions to send emails as the notification service account.

The steps are:

>The first step is part of the [prerequisites](https://github.com/jesusfer/entraid-apps-report/wiki/Installation-instructions#prerequisites).

1. Have the app registration ready.
    * This service principal is expected to be the same as the one used to connect to MS Graph.
    * Confirm the following permissions have been granted to the app in the Entra ID portal, in its API Permissions section:
        * *Office 365 Exchange Online* > *Application* > *Exchange.ManageAsApp*

        >Note: a new app will have by default the delegated Graph User.Read permission. This permission is not needed.
    * Make sure the app registration has a certificate associated and the certificate has been installed in the Automation Account.

2. Assign EXO roles to the application using EXO PowerShell so it has permissions to send emails and crawl application access policies.

Docs: [Official docs](https://learn.microsoft.com/en-us/powershell/exchange/app-only-auth-powershell-v2?view=exchange-ps)

There are two options to grant the required permissions in EXO:

1. (Recommended) Assign Roles directly to the service principal with a custom Management Scope
2. (Deprecated) Application Access Policies

## Connect to EXO

```PowerShell
$tenant = "contoso.onmicrosoft.com"
Connect-ExchangeOnline -Organization $tenant -Verbose -ShowBanner:$false
```

## Assign Roles directly to the service principal

1. Create a Management Scope to limit the mailboxes the service principal will have access to to send the email notification.

    >This scope will one have one member, the service account.

    Docs:
    * [New-ManagementScope](https://learn.microsoft.com/en-us/powershell/module/exchange/new-managementscope?view=exchange-ps)
    * [Recipient filter properties](https://learn.microsoft.com/en-us/powershell/exchange/recipientfilter-properties?view=exchange-ps)

    ```PowerShell
    $sendMailAs = "apps.notifications@example.onmicrosoft.com"
    $scope = New-ManagementScope -Name "Entra ID Apps Report SendMail" -RecipientRestrictionFilter "UserPrincipalName -eq '$sendMailAs'"
    $scope
    ```

2. Register the service principal in EXO.

    ```PowerShell
    $appId = "a9332347-d082-491e-8e91-1ff05afe770e"
    $objectId = "a6850a62-2313-4a38-b9f2-66a1c073163e"
    New-ServicePrincipal -AppId $appId -DisplayName "SP for Entra ID Apps Report"
    ```

3. Assign roles to the service principal.

    Docs:
    * [New-ManagementRoleAssignment](https://learn.microsoft.com/en-us/powershell/module/exchange/new-managementroleassignment?view=exchange-ps)

    Required permission|Reason
    -|-
    Application Mail.Send|To be able to send the notification email as the service account.
    View-only Configuration|To be able to gather current Application Access Policies information.

    ```PowerShell
    New-ManagementRoleAssignment -App $appId -CustomResourceScope $scope.Name -Role "Application Mail.Send"
    New-ManagementRoleAssignment -App $appId -Role "View-only Configuration"
    ```

4. Test the new permissions

    ```PowerShell
    Test-ServicePrincipalAuthorization -Identity $appId -Resource $sendMailAs
    Test-ServicePrincipalAuthorization -Identity $appId -Resource "admin@contoso.onmicrosoft.com"
    ```

>**Important note from the official docs:** Changes to app permissions are subject to cache maintenance that varies between 30 minutes and 2 hours depending on the app's recent usage. When testing configurations, the test command bypasses this cache. An app with no inbound calls to APIs will have its cache reset in 30 minutes, whereas an actively used app will keep its cache alive for up to 2 hours.

## Using a Role Group

### [To be completed]

```PowerShell
New-RoleGroup -Name "Entra ID Report" -Roles "Application Mail.Send","View-only Configuration" -CustomRecipientWriteScope $scope
$sp = Get-ServicePrincipal $objectId
Add-RoleGroupMember -Identity "Entra ID Report" -Member $sp.Identity
```
