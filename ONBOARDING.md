# GitHub Vars/Secrets Reference

**First, pick your `CLOUD_PROVIDER`** (`aws` / `gcp` / `oci`) - that's the
only thing that changes which block below applies. Everything else
(Infisical, Swarm) is identical regardless of cloud.

As of 2026-10-27, almost everything below lives in **Infisical**, not
GitHub. The shared values in `/shared/infra/deploy` and
`/shared/infra/swarm` are entered and maintained directly in Infisical by
operators in both the `staging` and `prod` environments. Terraform does
not create or update these shared values. The inventory access in section 2,
Infisical bootstrap settings in section 3, and production gate in section 6
are the GitHub settings.

## 1. Registry values - pick your cloud's block and enter the values in Infisical

### `CLOUD_PROVIDER = aws`

```bash
terraform output registry_hostname   # -> Infisical AWS_REGISTRY
terraform output aws_push_role_arn   # -> Infisical AWS_PUSH_ROLE_ARN
terraform output aws_staging_deploy_role_arn # -> staging AWS_DEPLOY_ROLE_ARN
terraform output aws_production_deploy_role_arn # -> prod AWS_DEPLOY_ROLE_ARN
terraform output aws_deployment_bucket_name # -> Infisical AWS_DEPLOYMENT_BUCKET
terraform output aws_staging_deployment_document_name # -> staging AWS_DEPLOY_DOCUMENT_NAME
terraform output aws_production_deployment_document_name # -> prod AWS_DEPLOY_DOCUMENT_NAME
terraform output swarm_manager_instance_id  # -> Infisical SWARM_MANAGER_INSTANCE_ID
```
Copy the complete ARN values (format:
`arn:aws:iam::<12-digit-account-id>:role/<role-name>`) into Infisical.
Do not enter just the IAM role name.
```
AWS_REGION = us-east-1
IMAGE_ARCH = arm64
```
Use the staging role and document outputs in the Infisical `staging`
environment. Use the production role and document outputs in the `prod`
environment. Enter the shared registry, bucket and manager instance ID in
`/shared/infra/deploy` in both environments.
No long-lived AWS credential is needed. GitHub Actions uses OIDC for ECR
pushes and SSM deployment access. The Swarm manager uses its EC2 instance
role to pull images from ECR. The SSM deploy role is restricted to the
configured repository names and GitHub `staging`/`production`
environments. Staging and production deploy roles and SSM documents are
separate; the staging role cannot invoke the production document or write
to the production S3 prefix.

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

## 2. Private image inventory access for deployments

The staging workflow reads the canonical image inventory from the `staging`
branch of `myschoolhr-infra`; production reads it from `main`. Keep the infra
`staging` branch reviewed and current, and protect `main` with required
reviews because each production deployment uses its latest committed
inventory. No per-repository inventory SHA variable needs to be maintained.
Because this organization uses the GitHub Free plan with private
repositories, configure this setting separately in every private service
repository that calls the deploy workflows:

- Secret `INFRA_REPOSITORY_READ_TOKEN`: a fine-grained token restricted to
  `MySchoolHR/myschoolhr-infra` with **Contents: read-only** permission.
  Do not use a token with write, administration, or organization permissions.
  Set an expiration and rotate it by updating each repository secret.
The backend deployment callers use `secrets: inherit`; the repository secret
must be available in each caller. The workflows fail if the token is missing,
invalid, or cannot read the private repository. Branch selection removes the
manual SHA update but does not remove this private-repository access
requirement.

## 3. Infisical bootstrap identifiers - same for every cloud

```bash
# Infisical UI
Org Settings > Machine Identities > myschoolhr-github-actions   -> INFISICAL_IDENTITY_ID
Project Settings > General > Slug                            -> INFISICAL_PROJECT_SLUG
```
```
INFISICAL_OIDC_AUDIENCE = https://github.com/MySchoolHR
INFISICAL_DOMAIN        = https://app.infisical.com
```

## 4. Swarm values - enter in Infisical in both environments, same for every cloud

**Step 1 - get the manager's IP:**
```bash
terraform output swarm_manager_public_ip
```
Enter the resulting IP as `SWARM_MANAGER_HOST` in `/shared/infra/swarm`.
For AWS deployments, store `SWARM_MANAGER_INSTANCE_ID` in `/shared/infra/deploy`
in both environments. The GitHub workflow invokes the manager through AWS
Systems Manager and does not need its SSH private key or host key. Terraform
operator provisioning still uses the local SSH key and operator CIDR.
Terraform does not create or update these values.

**Step 2 - the SSH-only values used by OCI/GCP deployments, worked example using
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
`/shared/infra/swarm`. Also store `SWARM_STAGING_NETWORK` and
`SWARM_PROD_NETWORK` there with the exact overlay network names created by
the stack. The workflows validate and use their matching environment's
values.

## 5. myschoolhr-workflows

Holds no vars/secrets of its own - don't set anything there.

## 6. Complete checklist - every name

### GitHub (Settings -> Secrets and variables -> Actions), same on every repo

Variables:
```
INFISICAL_IDENTITY_ID, INFISICAL_OIDC_AUDIENCE, INFISICAL_DOMAIN, INFISICAL_PROJECT_SLUG
```

`production` Environment only:
```
PRODUCTION_MANUAL_GATE_REQUIRED = true
```

`INFRA_REPOSITORY_READ_TOKEN` is configured separately in every private
service repository as described in section 2. There is no
`MYSCHOOLHR_INFRA_REF` variable.

Optional temporary CI bypass variables, also configured per service
repository, are:

```text
CI_SKIP_LINT = true
CI_SKIP_SCAN = true
```

They are disabled by default. Missing, empty, `false`, or any value other
than the exact lowercase string `true` keeps the checks enabled. These
variables skip reusable CI checks only. Staging and production deployment
image scans remain enabled.

### Infisical `/shared/infra/deploy`, both environments

```
CLOUD_PROVIDER, IMAGE_ARCH                          <- entered by hand, section 1
AWS_REGION, AWS_REGISTRY,
AWS_PUSH_ROLE_ARN,
AWS_DEPLOY_ROLE_ARN, AWS_DEPLOYMENT_BUCKET,
AWS_DEPLOY_DOCUMENT_NAME,
SWARM_MANAGER_INSTANCE_ID                           <- entered by hand from Terraform outputs (aws)
GCP_PROJECT, GCP_REGISTRY, GCP_REPOSITORY,
GCP_WORKLOAD_IDENTITY_PROVIDER,
GCP_PUSH_SERVICE_ACCOUNT, GCP_PULL_SERVICE_ACCOUNT  <- entered by hand, section 1 (gcp)
OCI_REGISTRY, OCI_NAMESPACE, OCI_PUSH_USERNAME,
OCI_PUSH_AUTH_TOKEN, OCI_PULL_USERNAME,
OCI_PULL_AUTH_TOKEN                                  <- entered by hand, section 1 (oci)
```

### Infisical `/shared/infra/swarm`, both environments

```
SWARM_MANAGER_HOST, SWARM_SSH_USER, SWARM_SSH_PRIVATE_KEY,
SWARM_SSH_KNOWN_HOSTS                                        <- OCI/GCP workflows only
SWARM_STAGING_ENV_FILE                                       <- both providers, staging env
SWARM_PROD_ENV_FILE                                          <- both providers, prod env
SWARM_STAGING_NETWORK, SWARM_PROD_NETWORK                   <- both providers
```

### In the repo's own workflow files, not Settings

`service_name`, `language`, `swarm_service`, `infisical_path`,
`secret_variable`, `image_variable`, `healthcheck_url` - copy another
repo's caller files as the template, change only these values. Optional
inputs `shared_infisical_path` (an extra shared Infisical folder merged
into the runtime env, e.g. `/shared/security/internal`) and
`runtime_env_allowlist` (comma-separated keys for services with strict
env loaders, e.g. the Gateway) are set per caller when needed.
