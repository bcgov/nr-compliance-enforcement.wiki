# CHES

This system uses Common Hosted Email Service (CHES) provided by the Natural Resource Sector Common Services to send email notifications to users.

Links:
- Homepage: https://digital.gov.bc.ca/bcgov-common-components/common-hosted-email-service/
- Repo: https://github.com/bcgov/common-hosted-email-service
- API docs: https://ches.api.gov.bc.ca/api/v1/docs/

## Implementation

In the NatCom backend, a lightweight `ches` module was made to house the calls to the external CHES API (for clarity, `ches` refers to the NatCom backend module, and CHES refers to the hosted service). Since the CHES service can send emails from any @gov.bc.ca email address, no endpoints were created that accept a sender / receiver. The `email` module holds the NatCom specific email logic including generating the email content, determining the sender and recipients, and producing any attachments. It then passes this to the `ches` service to handle the external API call to CHES.
**Note:** sending the request to the CHES API does not guarantee that the email will be sent, it simply adds the request to the queue.

## Testing

By default the email notifications are disabled via feature flag in the dev and test environments, and all email addresses stored in the database are set to the CEDS shared inbox. In order to test in one of these environments, you will need to manually enable the relevant feature flags in the database, and set the relevant email addresses accordingly.