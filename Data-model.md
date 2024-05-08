# Detailed data model

This is a description of the data stored in the storage account. This data is then loaded in the Power BI report with minimal modification.

>Anywhere in this document, `PK` means PrimaryKey and `RK` means RowKey. This is standard Storage Account table concepts.

Jump to:

* [Service principals](#service-principals)
* [App registrations](#app-registrations)
* [EXO Policies](#exo-policies)
* [Sent notifications](#sent-notifications)

## Service Principals

Storage Table: ServicePrincipals

[MS Graph: servicePrincipal resource](https://learn.microsoft.com/en-us/graph/api/resources/serviceprincipal?view=graph-rest-1.0)

```HTTP
GET /servicePrincipals?$select=accountEnabled,appId,appRoleAssignmentRequired,appRoles,displayName,id,keyCredentials,notes,oauth2PermissionScopes,passwordCredentials,preferredSingleSignOnMode,replyUrls,resourceSpecificApplicationPermissions,samlSingleSignOnSettings,servicePrincipalNames,servicePrincipalType,signInAudience&$expand=appRoleAssignedTo
```

<!-- GET /servicePrincipals?$select=id&$expand=appRoleAssignments
GET /servicePrincipals?$select=id&$expand=memberOf
GET /servicePrincipals?$select=id&$expand=transitiveMemberOf

GET /servicePrincipals?$select=id&$expand=federatedIdentityCredentials
Get-MgServicePrincipal -Property "id" -ExpandProperty "federatedIdentityCredentials" -All -Filter 'federatedIdentityCredentials/$count ne 0' -CountVariable graphCount -ConsistencyLevel eventual
$global:graphCount

# Must be done per service app
GET /servicePrincipals/{id}/oauth2PermissionGrants -->

Status|Property|Description
-|-|-
✓|`accountEnabled`|`true` if the service principal account is enabled; otherwise, `false`. If set to `false`, then no users will be able to sign in to this app, even if they are assigned to it
✓|`appId`|The unique identifier for the associated application
✓|`appRoleAssignmentRequired`|Specifies whether users or other service principals need to be granted an app role assignment for this service principal before users can sign in or apps can get tokens
✓|`appRoles`|The roles exposed by the application which this service principal represents.
✓|`displayName`|The display name for the service principal
✓|`id`|The unique identifier for the service principal
✓|`keyCredentials`|The collection of key credentials associated with the service principal
✓|`notes`|Free text field to capture information about the service principal, typically used for operational purposes
✓|`oauth2PermissionScopes`|The delegated permissions exposed by the application
✓|`passwordCredentials`|The collection of password credentials associated with the application
✓|`preferredSingleSignOnMode`|Specifies the single sign-on mode configured for this application. Azure AD uses the preferred single sign-on mode to launch the application from Microsoft 365 or the Azure AD My Apps. The supported values are `password`, `saml`, `notSupported`, and `oidc`
✓|`replyUrls`|The URLs that user tokens are sent to for sign in with the associated application, or the redirect URIs that OAuth 2.0 authorization codes and access tokens are sent to for the associated application
**pending**|`resourceSpecificApplicationPermissions`|The resource-specific application permissions exposed by this application
**pending**|`samlSingleSignOnSettings`|The collection for settings related to saml single sign-on
✓|`servicePrincipalNames`|Contains the list of identifiersUris, copied over from the associated application
✓|`servicePrincipalType`|Identifies whether the service principal represents an application, a managed identity, or a legacy application. Values: `Application`, `ManagedIdentity`, `Legacy`, `SocialIdp`
✓|`signInAudience`|Specifies the Microsoft accounts that are supported for the current application. Supported values: `AzureADMyOrg`, `AzureADMultipleOrgs`, `AzureADandPersonalMicrosoftAccount`, `PersonalMicrosoftAccount`

Status|Relationship|Description
-|-|-
✓|`appRoleAssignedTo`|App role assignments for this app or service, granted to users, groups, and other service principals
**pending**|`appRoleAssignments`|App role assignment for another app or service, granted to this service principal
**pending**|`federatedIdentityCredentials`|Federated identities for a specific type of service principal - managed identity
**pending**|`memberOf`|Get the groups that this service principal is a direct member of from the memberOf navigation property
**pending**|`transitiveMemberOf`|List the groups that this service principal is a member of. This operation is transitive and includes the groups that this service principal is a nested member of
**pending**|`oauth2PermissionGrants`|Delegated permission grants authorizing this service principal to access an API on behalf of a signed-in user

### ServicePrincipals table

PK | RK
-|-
ApplicationId | ServicePrincipal

Key | Value
-|-
AccountEnabled | accountEnabled
ApplicationId | appId
AppRoleAssignmentRequired | appRoleAssignmentRequired
AppRoleAssignmentCount | appRoleAssignedTo
DisplayName | displayName
ObjectId | id
NotifyUsers | notes
PreferredSingleSignOnMode | preferredSingleSignOnMode
ReplyUrls | replyUrls
ServicePrincipalNames | servicePrincipalNames
ServicePrincipalType | servicePrincipalType
SignInAudience | signInAudience

### oauth2PermissionScopes

PK | RK
-|-
ApplicationId|Scope-{ScopeId}

Key | Value
-|-
ApplicationId | appId
DisplayName | adminConsentDisplayName
Id | scopeId
Value | value
Type | 'Delegated'

### appRoles

PK | RK
-|-
ApplicationId|Role-{RoleId}

Key | Value
-|-
ApplicationId | appId
DisplayName | displayName
Id | roleId
Value | value
Type | 'Application'

### keyCredentials

PK | RK
-|-
ApplicationId|Certificates-{KeyId}

Key | Value
-|-
ApplicationId | appId
KeyId | keyId
Name | displayName
EndDateTime | endDateTime
ServicePrincipal | $true
Usage | usage
Type | type
Thumbprint | customKeyIdentifier

### passwordCredentials

PK | RK
-|-
ApplicationId|Secrets-{keyId}

Key | Value
-|-
ObjectId | id
ApplicationId | appId
KeyId | keyId
Name | displayName
EndDateTime | endDateTime

### appRoleAssignedTo

Assign an app role for this service principal to a user, group, or service principal.

[list-approleassignedto](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-list-approleassignedto?view=graph-rest-1.0)

PK | RK
-|-
ApplicationId|AppRolesAssignedTo-{assignmentId}

Key | Value
-|-
AssignmentId | assignmentId
ApplicationId | appId
AppRoleId | appRoleId
CreatedDateTime | createdDateTime
PrincipalType | principalType
PrincipalDisplayName | principalDisplayName
PrincipalId | principalId

## App Registrations

Storage Table: Applications

[MS Graph: application resource type](https://learn.microsoft.com/en-us/graph/api/resources/application?view=graph-rest-1.0)

```HTTP
/applications?$select=api,appId,appRoles,createdDateTime,displayName,id,identifierUris,isDeviceOnlyAuthSupported,isFallbackPublicClient,keyCredentials,passwordCredentials,publicClient,requiredResourceAccess,samlMetadataUrl,signInAudience,spa,tags,web&$expand=owners($levels=max;$select=id,displayName,userPrincipalName,mail)
```

Status|Property|Description
-|-|-
**pending**|`api`|Specifies settings for an application that implements a web API
✓|`appId`|The unique identifier for the application that is assigned to an application by Azure AD
✓|`appRoles`|The collection of roles defined for the application. With app role assignments, these roles can be assigned to users, groups, or service principals associated with other applications
✓|`createdDateTime`|The date and time the application was registered
✓|`displayName`|The display name for the application
✓|`id`|Unique identifier for the application object
✓|`identifierUris`|Also known as App ID URI, this value is set when an application is used as a resource app
✓|`isDeviceOnlyAuthSupported`|Specifies whether this application supports device authentication without a user
✓|`isFallbackPublicClient`|Specifies the fallback application type as public client, such as an installed application running on a mobile device
✓|`keyCredentials`|The collection of key credentials associated with the application
✓|`passwordCredentials`|The collection of password credentials associated with the application
**pending**|`publicClient`|Specifies settings for installed clients such as desktop or mobile devices
✓|`requiredResourceAccess`|Specifies the resources that the application needs to access. This property also specifies the set of delegated permissions and application roles that it needs for each of those resources
✓|`samlMetadataUrl`|The URL where the service exposes SAML metadata for federation. This property is valid only for single-tenant applications
✓|`signInAudience`|Specifies the Microsoft accounts that are supported for the current application. Possible values: `AzureADMyOrg`, `AzureADMultipleOrgs`, `AzureADandPersonalMicrosoftAccount` (default), and `PersonalMicrosoftAccount`
**pending**|`spa`|Specifies settings for a single-page application, including sign out URLs and redirect URIs for authorization codes and access tokens
✓|`tags`|Custom strings that can be used to categorize and identify the application
**pending**|`web`|Specifies settings for a web application

Status|Relationship|Description
-|-|-
✓|`owners`($levels=max; $select=id,displayName,userPrincipalName,mail)|Directory objects that are owners of the application
**pending**|`federatedIdentityCredentials`|Federated identities for applications

### App Registration

PK | RK
-|-
ApplicationId|Application

Key | Value
-|-
ApplicationId | appId
CreatedDate | createdDateTime
DisplayName | displayName
ObjectId | id
IsDeviceOnlyAuthSupported | isDeviceOnlyAuthSupported
IsFallbackPublicClient | isFallbackPublicClient
SamlMetadataUrl | samlMetadataUrl
SignInAudience | signInAudience

### keyCredentials

PK | RK
-|-
ApplicationId|Certificates-{keyId}

Key | Value
-|-
ObjectId | id
ApplicationId | appId
KeyId | keyId
Name | displayName
EndDateTime | endDateTime
ServicePrincipal | $false

### passwordCredentials

PK | RK
-|-
ApplicationId|Secrets-{keyId}

Key | Value
-|-
ObjectId | id
ApplicationId | appId
KeyId | keyId
Name | displayName
EndDateTime | endDateTime

### owners

PK | RK
-|-
ApplicationId|Owners-{upn}

Key | Value
-|-
ObjectId | id
ApplicationId | appId
UPN | $upn
Mail | mail

### requiredResourceAccess

Inner loop of resourceAccess.

PK | RK
-|-
ApplicationId|Permissions-resourceAppId-accessId-accessType

Key | Value
-|-
ObjectId | applicationId
ApplicationId | applicationAppId
ResourceAppId | resourceAppId
ResourceAccessId | accessId
ResourceAccessType | accessType

## EXO Policies

Storage Table: ApplicationPolicies

PK | RK
-|-
ApplicationId | Policy

Key | Value
-|-
ApplicationId | ApplicationId
Name | Policy ScopeName
Identity | Policy ScopeIdentity
Description | Policy Description
GroupId | GroupId
AccessRight | Policy AccessRight
ShardType | Policy ShardType
IsValid | Policy IsValid

## Sent notifications

Storage Table: SentNotifications

PK | RK
-|-
ApplicationId | Credential Key Id

Key | Value
-|-
Notification30 | Notification date of the first notification.
Notification15 | Notification date of the second notification. Will be null if the second notification has not been sent yet.
