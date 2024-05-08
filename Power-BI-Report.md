This is an overview of how the report shows the gathered information. Information about the data model is available [here](https://github.com/jesusfer/entraid-apps-report/wiki/Data-model).

## Overview

This is the welcome page. Use it to have a quick glance of expiring and expired credentials.

![page-overview](img/page-overview.png)

## App registrations

This page shows the list of app registrations in the tenant.

Filters:

- App name.
- App Id.
- Creation date.
- Supported accounts (single, multi-tenant, etc).
- If the app only has MS Graph's User.Read.
- If the app has any other delegated permission.
- If the app has any application permission.
- If the app has any EXO Application Access Policy assigned.
- By permission assigned. Permissions shown here have been granted to at least one app.

![app-registrations](img/page-app-registrations.png)

## Enterprise applications

Also known as service principals, this page shows the list of app registrations in the tenant.

Filters:

- Service principal name
- App Id
- Reply URL
- If the app needs to be assigned to users or groups so they can use it.
- By number of assigned principals to the app.
- If the service principal has an app registration in this tenant.
- If the service principal has an owner. Review [this information](https://github.com/jesusfer/entraid-apps-report/wikiEmail-Notifications about what this means.

![enterprise-applications](img/page-enterprise-applications.png)

## Expiring app credentials

These are the credentials associated with an app registration that will expire in the future.
Use the relative date slicer in the top right to choose how far in the future to look up. The default is 1 month in the future.

![expiring-app-credentials](img/page-expiring-app-credentials.png)

## Expiring SP credentials

Same as the previous page but with credentials associated with a service principal.

![expiring-sp-credentials](img/page-expiring-sp-credentials.png)

## Expired app credentials

This page shows expired app registration credentials as of the current day. Some tenant admins like to clean them up.

![expired-app-credentials](img/page-expired-app-credentials.png)

## Exchange Online Application Access Policies

A list of EXO Application Access Policies and their associated app registration/service principal and restriction group.
Use the group URL link to open the members page of the group in the Entra ID portal.

![application-access-policies](img/page-application-access-policies.png)

## Hidden pages

There are some hidden drill-through pages to show detailed information about app registrations and service principals. In any table that shows the `App Id` of an app or service principal the report supports drilling-through.

### App Registration details

Detailed information about an app registration. Use the link in the top right to open its page in the Entra ID portal.

![app-registration-details](img/page-app-registration-details.png)

### Enterprise Application details

Detailed information about a service principal. Use the link in the top right to open its page in the Entra ID portal.

![enterprise-application-details](img/page-enterprise-application-details.png)

## Data model

This is the data model of the report, which matches the data in [the data model](https://github.com/jesusfer/entraid-apps-report/wiki/Data-model).

![report-data-model](img/report-data-model.png)
