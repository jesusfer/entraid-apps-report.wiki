# Entra ID Apps Report

This solution gathers information about App Registrations and Service Principals of an Entra ID tenant and shows the information in a Power BI report.

There’s also some extra information like expiring credentials, permissions granted to the apps, and EXO policies tied to these apps.

## Features

* Power BI report with information of App Registrations and Service Principals.
* Email notifications of expiring credentials to application owners (see [email notifications](notifications.md)).
* EXO Application Access Policies related to the tenant's service principals.

### Planned features

* Information about EXO Role assignments to service principals.

## Solution diagram

The solution uses these Azure resources:

Resource|Reason
-|-
Automation Account | Used to execute the runbooks that gather information from Entra ID
Storage Account (tables) | Used to store the information about apps, service principals and sent notifications.

A diagram to show the architecture:

![solution-diagram](img/solution-diagram.png)

## Setup

The deployment consists of several steps:

1. Create all the Azure resources.
2. Set up variables in the Automation account.
3. Schedule the runbooks.
4. Connect and publish the report.

Head over to the [install docs](https://github.com/jesusfer/apps-report/wiki/install) to get started.

## More information

More information available here:
- [Detailed data model](data.md)
- [Configuration variables](https://github.com/jesusfer/apps-report/wiki/install#configuration-variables)

### Runbooks

Automation runbooks automate crunching the data and sending email notifications. Several runbooks exists:

Runbook | Description | Schedule
-|-|-
directory-sync.ps1 | Get data from MS Graph | Daily
exo-policies.ps1 | Get data from EXO | Daily
email-notifications.ps1 | Send email notifications of expiring notifications | Daily

> The schedule of the data gathering runbooks can be adjusted as needed, but the `email-notifications.ps1` runbook expects to be run daily to work properly.
