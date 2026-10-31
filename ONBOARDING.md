# GitHub Vars/Secrets Reference

**First, pick your `CLOUD_PROVIDER`** (`aws` / `gcp` / `oci`) - that's the
only thing that changes which block below applies. Everything else
(Infisical, Swarm) is identical regardless of cloud.

As of 2026-10-27, almost everything below lives in **Infisical**, not
GitHub. The shared values in `/shared/infra/deploy` and
`/shared/infra/swarm` are entered and maintained directly in Infisical by
operators in both the `staging` and `prod` environments. Terraform does
not create or update these shared values. Only section 2 and the top of
section 5 are actually GitHub settings.

## 1. Registry values - pick your cloud's block and enter the values in Infisical

### `CLOUD_PROVIDER = aws`

```bash
terraform output registry_hostname   # -> Infisical AWS_REGISTRY
terraform output aws_push_role_arn   # -> Infisical AWS_PUSH_ROLE_ARN
terraform output aws_pull_role_arn   # -> Infisical AWS_PULL_ROLE_ARN
```
Copy the complete ARN values (format:
`arn:aws:iam::<12-digit-account-id>:role/<role-name>`) into Infisical.
Do not enter just the IAM role name.
```
AWS_REGION = us-east-1
IMAGE_ARCH = arm64
```
Use the Terraform outputs above for the registry and role values, then
enter them in `/shared/infra/deploy` in both environments. No long-lived
cloud credential is needed - deployments use OIDC.

### `CLOUD_PROVIDER = gcp`

```bash
terraform output registry_hostname           # -> Infisical GCP_REGISTRY
terraform output repository_name             # -> Infisical GCP_REPOSITORY
terraform output workload_identity_provider  # -> Infisical GCP_WORKLOAD_IDENTITY_PROVIDER
terraform output push_service_account_email  # -> Infisical GCP_PUSH_SERVICE_ACCOUNT
terraform output pull_service_account_email  # -> Infisical GCP_PULL_SERVICE_ACCOUNT
```
```
GCP_PROJECT = your gcp_project_id
IMAGE_ARCH  = amd64
```
Use the Terraform outputs above for the registry and identity values, then
enter them in `/shared/infra/deploy` in both environments. No long-lived
cloud credential is needed - deployments use Workload Identity. Use the
full WIF provider resource name and full service-account email outputs;
the workflows validate their expected formats before authenticating.

### `CLOUD_PROVIDER = oci`

OCIR isn't Terraform-managed - enter these by hand, directly in Infisical
under `/shared/infra/deploy`, both environments:
```
OCI_REGISTRY   = your region's OCIR hostname
OCI_NAMESPACE  = your OCI tenancy namespace
IMAGE_ARCH     = arm64
OCI_PUSH_USERNAME, OCI_PUSH_AUTH_TOKEN
OCI_PULL_USERNAME, OCI_PULL_AUTH_TOKEN
```
Use the OCIR registry hostname and tenancy namespace exactly as OCI
provides them. Usernames must use the OCI-supported tenancy/user format;
the workflows validate the registry, namespace, and username shapes before
logging in. Auth tokens are validated by the registry during login.

## 2. Infisical bootstrap identifiers - the only GitHub Variables, same for every cloud

```bash
# Infisical UI
Org Settings > Machine Identities > myschoolhr-github-actions   -> INFISICAL_IDENTITY_ID
Project Settings > General > Slug                            -> INFISICAL_PROJECT_SLUG
```
```
INFISICAL_OIDC_AUDIENCE = https://github.com/MySchoolHR
INFISICAL_DOMAIN        = https://app.infisical.com
```

## 3. Swarm values - enter in Infisical in both environments, same for every cloud

**Step 1 - get the manager's IP:**
```bash
terraform output swarm_manager_public_ip
```
Enter the resulting IP as `SWARM_MANAGER_HOST` in `/shared/infra/swarm`.
Also enter `SWARM_SSH_USER` and the private key as `SWARM_SSH_PRIVATE_KEY`.
Terraform does not create or update these values.

**Step 2 - the two values Terraform can't derive**, worked example using
`35.175.144.247` / `myschoolhr_aws` - swap both for your own if different,
type nothing else differently. **`-i ~/.ssh/myschoolhr_aws` is required** -
plain `ssh` with no `-i` tries your default keys and fails with
"Permission denied (publickey)". Don't use `sudo ssh` either - that's a
different, unrelated problem:
```bash
ssh-keyscan 35.175.144.247                                                      # -> SWARM_SSH_KNOWN_HOSTS (same value, both environments)
ssh -i ~/.ssh/myschoolhr_aws ubuntu@35.175.144.247 'realpath ~/swarm/.env.staging'  # -> SWARM_STAGING_ENV_FILE, staging environment
ssh -i ~/.ssh/myschoolhr_aws ubuntu@35.175.144.247 'realpath ~/swarm/.env'          # -> SWARM_PROD_ENV_FILE, prod environment
```

Store `SWARM_STAGING_ENV_FILE` in the Staging Infisical environment and
`SWARM_PROD_ENV_FILE` in the `prod` Infisical environment, both under
`/shared/infra/swarm`. The staging and production workflows validate and
use their matching key.

## 4. myschoolhr-workflows

Holds no vars/secrets of its own - don't set anything there.

## 5. Complete checklist - every name

### GitHub (Settings -> Secrets and variables -> Actions), same on every repo

Variables:
```
INFISICAL_IDENTITY_ID, INFISICAL_OIDC_AUDIENCE, INFISICAL_DOMAIN, INFISICAL_PROJECT_SLUG
```

`production` Environment only:
```
PRODUCTION_MANUAL_GATE_REQUIRED = true
```

No GitHub Secrets, anywhere. That's the entire GitHub-side list.

### Infisical `/shared/infra/deploy`, both environments

```
CLOUD_PROVIDER, IMAGE_ARCH                          <- entered by hand, section 1
AWS_REGION, AWS_REGISTRY,
AWS_PUSH_ROLE_ARN, AWS_PULL_ROLE_ARN                <- entered by hand, section 1 (aws)
GCP_PROJECT, GCP_REGISTRY, GCP_REPOSITORY,
GCP_WORKLOAD_IDENTITY_PROVIDER,
GCP_PUSH_SERVICE_ACCOUNT, GCP_PULL_SERVICE_ACCOUNT  <- entered by hand, section 1 (gcp)
OCI_REGISTRY, OCI_NAMESPACE, OCI_PUSH_USERNAME,
OCI_PUSH_AUTH_TOKEN, OCI_PULL_USERNAME,
OCI_PULL_AUTH_TOKEN                                  <- entered by hand, section 1 (oci)
```

### Infisical `/shared/infra/swarm`, both environments

```
SWARM_MANAGER_HOST, SWARM_SSH_USER, SWARM_SSH_PRIVATE_KEY  <- entered by hand, section 3
SWARM_SSH_KNOWN_HOSTS, SWARM_STAGING_ENV_FILE                <- entered by hand, section 3 (staging)
SWARM_PROD_ENV_FILE                                          <- entered by hand, section 3 (prod)
```

### In the repo's own workflow files, not Settings

`service_name`, `language`, `swarm_service`, `infisical_path`,
`secret_variable`, `image_variable`, `healthcheck_url` - copy another
repo's caller files as the template, change only these seven values.
