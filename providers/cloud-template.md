# Cloud provider: <name>

Copy this file to `cloud-<name>.md` and replace every `<...>`. It fills in
sections 3 and 4 of the [main guide](../mobile-app-launch-guide.md).
See [cloud-aws.md](cloud-aws.md) for a finished example.

## Service map

Starting points only: check that each one fits before choosing it. You can mix
providers, for example a separate email or AI service.

| Need | AWS | Google Cloud | Azure | This app uses |
|---|---|---|---|---|
| Run the API | Lambda, ECS | Cloud Run | Functions, Container Apps | `<...>` |
| Database | DynamoDB, RDS | Firestore, Cloud SQL | Cosmos DB, Azure SQL | `<...>` |
| File storage | S3 | Cloud Storage | Blob Storage | `<...>` |
| User sign-in | Cognito | Identity Platform, Firebase Auth | Entra External ID | `<...>` |
| Email to users | SES | a third-party service | Communication Services | `<...>` |
| Secrets | SSM, Secrets Manager | Secret Manager | Key Vault | `<...>` |
| Website and CDN | CloudFront + S3 | Firebase Hosting, Cloud CDN | Static Web Apps, Front Door | `<...>` |
| AI models | Bedrock | Vertex AI | Azure AI Foundry | `<...>` |
| Logs and alarms | CloudWatch | Cloud Monitoring | Azure Monitor | `<...>` |
| Budget alerts | AWS Budgets | Cloud Billing budgets | Cost Management | `<...>` |

## Start early

| What needs approval | Typical wait | Where to request it |
|---|---|---|
| Quota increases | `<...>` | `<...>` |
| Sending email to real users | `<...>` | `<...>` |
| Access to AI models | `<...>` | `<...>` |

## Account

- [ ] Own account or project for this app, or shared? Which quotas are shared? `<...>`
- [ ] Billing is active, and any free-tier limits or sleeping are acceptable in
  prod: `<...>`
- [ ] Alert email and monthly budget: `<steps>`

## Website hosting

- [ ] HTTPS certificate (automatic or manual, any region rule): `<steps>`
- [ ] DNS record for the domain (type, name, target): `<...>`

## Sign-up emails

- [ ] Verify the domain (DKIM, SPF): `<steps>`
- [ ] Lift any sandbox or test-mode limit: `<steps>`

## Quotas and AI models

- [ ] Command or page that shows the **applied** quotas: `<...>`
- [ ] One real call to each AI model works: `<command>`

## Secrets

- [ ] Where prod secrets live, and the naming pattern: `<...>`
- [ ] Command to copy a secret without showing it: `<...>`

## Deploy and check

- [ ] Deploy command: `<...>`
- [ ] Rollback command: `<...>`
- [ ] Where to see deploy status, logs and alarms: `<...>`
- [ ] Database backups are on, and a restore has been tried: `<...>`
- [ ] Then do the provider-neutral checks in section 4 of the main guide.

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| `<...>` | `<...>` | `<...>` |
