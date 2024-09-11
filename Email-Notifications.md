The solution can send email notifications to an application owner when a credential is close to its expiration date.

In many organizations, the person responsible for an application is not the owner of application registration in the directory and may not even be able to renew the credential themselves.

For these cases, the solution will look for owners in the notes section of a service principal. The notes section is a free text section where any text can be written. The runbook looks for an email address in the notes, matching the following regular expression: `(owner|propietario)[=:]([\w@.-_]+)`. This regexp is defined in the `directory-sync.ps1` runbook. You can update it if needed to match your own nomenclature.

![sp-notes](img/sp-notes.png)

In the report, these owners will be referred as `Notification users` or similar strings. In this documentation, they may also be referred as `owners`.

The runbook `email-notifications.ps1` should be scheduled to run every day. It will send two expiration notifications for any type of credential, secret or certificate.
The notifications are sent 30 and 15 days before the expiration. The first notification is sent with `normal` importance. The second is sent with `high` importance.

## Email content

The expected and recommended value for the body is an HTML email. If you won't be sending an HTML email, then find the function `New-Email` in the `email-notifications.ps1` runbook to change how the email is sent.

### Replacement variables

The body can contain special tokens that will be replaced before sending the email. These tokens allow to have a dynamic content in the email.

These tokens are:

Token | Value
-|-
{appId} | Application Id
{appName} | Application display name
{keyId} | KeyId of the expiring secret or certificate
{keyName} | Name of the expiring secret or certificate
{expirationTime} | The expiration date (review note below)

>The locale of the expiration date can be specified in the `Get-DateString` function in the `email-notifications.ps1` runbook. The default value is en-US. You can also customize the format of the date.
