# Cloud provider: AWS

Fills in sections 3 and 4 of the [main guide](../mobile-app-launch-guide.md).
For another cloud, copy [cloud-template.md](cloud-template.md).

## Start early

| What | Typical wait |
|---|---|
| Quota increases, especially Bedrock models | days to weeks |
| SES production access (to email real users) | about a day, sometimes more |

## Account

- [ ] Decide whether the app gets its own account. Quotas, such as Bedrock requests
  per minute, are shared by everything in one account.
- [ ] Set an **alert email** and a **monthly budget**, and click the link in the
  SNS confirmation email.

## Website hosting (CloudFront)

- [ ] Request the HTTPS certificate in ACM. CloudFront needs it in `us-east-1`. Add
  its validation CNAME at your DNS provider, without proxying.
- [ ] After the prod deploy, point the domain at `<distribution>.cloudfront.net`.
  For the root domain, use a Route 53 alias, or a DNS provider that flattens a root
  `CNAME`. On Cloudflare: type `CNAME`, name `@`, proxy status **DNS only** (grey
  cloud).

## Sign-up emails (SES)

- [ ] Verify the domain (DKIM), then request **production access**. Without it,
  confirmation codes don't reach real users.

## Quotas and AI models (Bedrock)

- [ ] **Check the real quotas, not the documented defaults.** New accounts can be
  set far below them, for example 10 requests a minute where the default is 10,000.

  ```bash
  aws service-quotas list-service-quotas --service-code bedrock \
    --query "Quotas[?contains(QuotaName, '<model name>')].[QuotaCode,QuotaName,Value]" --output table
  ```

- [ ] **Test each model with one real call.** A model can show as available and
  authorized and still refuse every call.

## Secrets (SSM Parameter Store)

- [ ] Store prod secrets as `SecureString`, for example `/<app>/prod/<name>`.
- [ ] To copy a secret without showing it (macOS):

  ```bash
  aws ssm get-parameter --name /<app>/prod/<name> \
    --with-decryption --query Parameter.Value --output text | tr -d '\n' | pbcopy
  ```

## Deploy and check

- [ ] Commit everything, run the tests, then deploy prod from a clean tree.
- [ ] The CloudFormation stacks finished and no CloudWatch alarms are firing.
- [ ] Then do the provider-neutral checks in section 4 of the main guide.

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| Bedrock: `<model> is not available for this account` | AWS restricts the model for the account; it isn't IAM or the model ID | Ask AWS Sales or Support; launch on a model that works, or use another AI provider |
| Bedrock is throttled at low traffic | The applied quota is far below the default | Open a Support case that quotes both the applied and default values |
| Support sends you to Sales, and Sales sends you back | Automated replies | Reply on the original Support case and ask them to route it internally |
