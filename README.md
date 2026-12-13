# GitHub Actions - Reusable Terraform / OpenTofu Workflows

<!-- LOGO -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://nuvibit.com/images/logo/logo-nuvibit-banner.png">
  <source media="(prefers-color-scheme: light)" srcset="https://nuvibit.com/images/logo/logo-nuvibit-banner-dark.png">
  <img alt="Nuvibit - Sovereign AWS Platforms" src="https://nuvibit.com/images/logo/logo-nuvibit-banner.png" width="400">
</picture>
<br/>
<br/>

<!-- DESCRIPTION -->
Reusable [GitHub Workflows](https://docs.github.com/en/actions/learn-github-actions/) to run state-of-the-art Terraform and OpenTofu pipelines with flexible deployment strategies. 
Built by **Nuvibit**, the leading specialist in **sovereign AWS platforms** and creator of the **Nuvibit Terraform Collection (NTC)**.

## 🚀 **Two Workflow Categories**

This collection provides workflows for **two distinct Infrastructure as Code scenarios**:

### **📦 Infrastructure Deployment Workflows**
For deploying and managing infrastructure on AWS using Terraform/OpenTofu:

- **Primary Workflow**: `terraform-stack.yml`
- **Purpose**: Deploy infrastructure changes to cloud environments
- **Target**: Infrastructure repositories, environment-specific deployments
- **Features**: Quality gates, optional plan/apply execution, multi-environment support

### **🔧 Module Development Workflows**  
For developing, testing, and releasing reusable Terraform modules:

- **Workflows**: `terraform-module-test.yml` + `terraform-module-release.yml`
- **Purpose**: Automated testing with Terratest and semantic versioning releases
- **Target**: Terraform module repositories, library development
- **Features**: OIDC authentication, matrix testing with dynamic provider versions, automated releases

## 🔄 **Deployment Approaches (Infrastructure Workflows)**

The infrastructure deployment workflows support **two distinct deployment patterns**:

### **1. 🔧 Hybrid Approach - Static Checks + External IaC Platform**
Perfect for teams using dedicated IaC management platforms while maintaining quality gates in GitHub:

- **GitHub Actions Role**: Performs all static code quality checks (format, docs, lint, security)
- **External Platform Role**: Handles terraform plan/apply execution  
- **Supported Platforms**: [Terraform Cloud](https://cloud.hashicorp.com/products/terraform), [Spacelift](https://spacelift.io/), [Atlantis](https://www.runatlantis.io/), and other IaC platforms
- **Benefits**: Leverage specialized IaC tooling while maintaining code quality standards
- **Configuration**: Set `enable_terraform_execution: false` (default)

### **2. 🔄 Complete CI/CD - Full GitHub Actions Pipeline**  
Ideal for teams wanting a complete Infrastructure as Code pipeline within GitHub Actions:

- **GitHub Actions Role**: Handles everything - quality checks AND terraform execution
- **Deployment Flow**: Plan on PR → Apply on merge to main branch
- **Features**: Plan/apply summaries in workflow results, automated execution, full workflow visibility
- **Benefits**: Single platform for all IaC operations, simplified toolchain
- **Configuration**: Set `enable_terraform_execution: true`

Both approaches support **Terraform** and **OpenTofu**, provide comprehensive quality gates, and integrate seamlessly with cloud providers for infrastructure deployment.
<br><br>

## Quick Start
Choose the appropriate workflow category for your use case:

### **📦 Infrastructure Deployment**
- [Terraform Stack Workflow](#terraform-stack-workflow) - Deploy infrastructure with quality gates and optional execution
- [Workflow Trigger](#workflow-trigger) - Trigger dependent workflows for stack orchestration

### **🔧 Module Development**  
- [Terraform Module Test Workflow](#terraform-module-test-workflow) - Automated testing with Terratest
- [Terraform Module Release Workflow](#terraform-module-release-workflow) - Automated semantic versioning and releases
- [NTC Registry Publish Workflow](#ntc-registry-publish-workflow) - Publish released NTC module versions to the NTC Registry
<br><br>

## 🔒 **Enhanced Security Model**

All workflows use **GitHub Apps** instead of the default `GITHUB_TOKEN` for enhanced security:

### **Why GitHub Apps?**
- **Scoped Permissions**: Apps can be granted specific, minimal permissions
- **No User Association**: Not tied to individual user accounts  
- **Audit Trail**: All actions are logged and attributed to the app
- **Token Refresh**: Short-lived tokens that refresh automatically
- **Repository-Specific**: Access can be limited to specific repositories

### **Required Setup**
1. **Create a GitHub App** in your organization settings
2. **Grant Permissions**: `contents: write`, `pull-requests: write`, `issues: write`, `checks: write`
3. **Install App**: Install on repositories / organization where workflows will run
4. **Set Secrets**: Store App ID and private key as repository / organization secrets

### **Private Module Access**
For accessing private Terraform modules hosted on Github, create a separate GitHub App with:
- **Permissions**: `contents: read`, `metadata: read` 
- **Repository Access**: Only the module repositories needed
- **Principle of Least Privilege**: Minimal access for maximum security

## Configuration Repositories (optional)
- [`github-tflint-config`](https://github.com/nuvibit/github-tflint-config)
- [`github-terratest-config`](https://github.com/nuvibit/github-terratest-config)
- [`github-terraform-semantic-release-config`](https://github.com/nuvibit/github-terraform-semantic-release-config)
<br><br>

## Referenced Github Actions
The reusable Github Workflows include the following public Github Actions:

- [`@actions/checkout`](https://github.com/actions/checkout)
- [`@actions/download-artifact`](https://github.com/actions/download-artifact)
- [`@actions/upload-artifact`](https://github.com/actions/upload-artifact)
- [`@actions/setup-go`](https://github.com/actions/setup-go)
- [`@actions/create-github-app-token`](https://github.com/actions/create-github-app-token)
- [`@ad-m/github-push-action`](https://github.com/ad-m/github-push-action)
- [`@aws-actions/configure-aws-credentials`](https://github.com/aws-actions/configure-aws-credentials)
- [`@cycjimmy/semantic-release-action`](https://github.com/cycjimmy/semantic-release-action)
- [`@hashicorp/setup-terraform`](https://github.com/hashicorp/setup-terraform)
- [`@opentofu/setup-opentofu`](https://github.com/opentofu/setup-opentofu)
- [`@reviewdog/action-tflint`](https://github.com/reviewdog/action-tflint)
- [`@reviewdog/action-trivy`](https://github.com/reviewdog/action-trivy)
- [`@terraform-docs/gh-actions`](https://github.com/terraform-docs/gh-actions)
- [`@terraform-linters/tflint-load-config-action`](https://github.com/terraform-linters/tflint-load-config-action)

In addition to these Github Actions, custom bash scripts are run to avoid using [unverified actions](https://docs.github.com/de/apps/publishing-apps-to-github-marketplace/github-marketplace-overview/about-marketplace-badges#for-github-actions).


>## Terraform Stack Workflow
* **Purpose**: Deploy and manage infrastructure on AWS using Terraform/OpenTofu
* **Target**: Infrastructure repositories, environment-specific deployments, cloud resource management
* This workflow provides a complete Terraform/OpenTofu CI/CD pipeline with quality gates
* Supports both Terraform and OpenTofu  
* **Flexible deployment modes**: Static checks only OR complete CI/CD with execution
* Optional terraform plan on pull requests and apply on push to default branch

### 🎯 **Use Case Selection**

**Static Checks Mode** (`enable_terraform_execution: false`)
- Use when leveraging external IaC platforms (Terraform Cloud, Spacelift, etc.)
- GitHub Actions handles quality assurance (format, docs, lint, security)
- External platform handles terraform plan/apply execution
- Ideal for enterprise environments with dedicated IaC tooling

**Complete CI/CD Mode** (`enable_terraform_execution: true`)  
- Use for full GitHub Actions-based Infrastructure as Code pipeline
- All operations (quality checks + terraform execution) in GitHub Actions
- Plan results posted as PR comments, apply on merge to main
- Perfect for teams wanting unified workflow platform

### :white_check_mark: Features
* **Terraform/OpenTofu Support**: Seamless switching between tools
* **Quality Gates**: Format, documentation, lint, and security checks
* **OPA Policy Validation**: Enforce custom policies on Terraform plans with Open Policy Agent
* **Optional Execution**: Enable terraform plan/apply with simple toggle
* **Lock File Enforcement**: Optionally run init with a read-only dependency lock file so provider versions only change through reviewed commits
* **GitHub App Authentication**: Enhanced security with scoped tokens instead of GITHUB_TOKEN
* **Private Module Support**: Access private Terraform modules via GitHub App authentication
* **Private Registry Support**: Support for private Terraform module registries
* **AWS OIDC Integration**: Secure, keyless authentication with AWS using OpenID Connect
* **Workflow Summaries**: Plan and apply results displayed in GitHub workflow summaries
* **Branch Protection**: Apply only runs on specified default branch
* **Flexible Configuration**: Extensive customization options

### Workflow Steps
The Terraform Stack workflow consists of the following steps:

`Optional Quality Gates (enabled by default)`
1. **Terraform Format** - Code formatting with auto-commit (can be disabled with `enable_terraform_fmt: false`)
2. **Terraform Docs** - Documentation generation (can be disabled with `enable_terraform_docs: false`)
3. **Terraform Lint** - Static code analysis with TFLint (can be disabled with `enable_terraform_lint: false`)
4. **Terraform Security** - Security scanning with Trivy (can be disabled with `enable_terraform_security: false`)

`Optional Execution (disabled by default)`
5. **Terraform Plan** - On pull requests and manual triggers on non-default branches (results in workflow summary)
6. **OPA Policy Check** - Validate Terraform plan against custom policies (can be enabled with `enable_opa_policy_check: true`)
7. **Terraform Apply** - On push to default branch or manual trigger on default branch (auto-approve)
8. **Workflow Summary** - Centralized status reporting with skip indicators


### Inputs [Terraform Stack Workflow]
| Name | Description | Default | Required |
|------|-------------|---------|----------|
| `github_runner` | Name of GitHub-hosted runner or self-hosted runner | `ubuntu-latest` | false |
| `use_opentofu` | Use OpenTofu instead of Terraform | `false` | false |
| `enable_terraform_fmt` | Enable terraform fmt to format code | `true` | false |
| `enable_terraform_docs` | Enable terraform-docs to generate documentation | `true` | false |
| `enable_terraform_lint` | Enable tflint to lint terraform code | `true` | false |
| `enable_terraform_security` | Enable trivy to scan terraform code for security issues | `true` | false |
| `enable_terraform_execution` | Enable terraform plan on pull requests and apply on push to default branch | `false` | false |
| `aws_default_region` | Default AWS region to use for terraform execution | `eu-central-1` | false |
| `aws_oidc_role_arn` | AWS OIDC role ARN to assume for terraform execution | `""` | false |
| `terraform_version` | Terraform/OpenTofu version used inside github action | `latest` | false |
| `enforce_lockfile` | Run init with `-lockfile=readonly`; fails if `.terraform.lock.hcl` is missing or out of date | `false` | false |
| `terraform_working_directory` | A relative path starting with '.' that Terraform will execute within | `.` | false |
| `terraform_modules_auth` | Authentication method for private modules (none/github-app) | `none` | false |
| `terraform_modules_github_owner` | GitHub owner/organization name for private modules | `""` | false |
| `terraform_registry_hostname` | Hostname of Terraform module registry (public or private) | `app.terraform.io` | false |
| `enable_opa_policy_check` | Enable OPA policy validation on Terraform plan | `false` | false |
| `opa_version` | OPA version to use in github action | `latest` | false |
| `opa_policy_repo` | Repository where OPA policies are stored | `nuvibit/terraform-opa-policies` | false |
| `opa_policy_repo_paths` | JSON array of policy paths/patterns to apply | `[]` | false |
| `opa_policy_repo_ref` | Ref or branch of opa_policy_repo | `main` | false |
| `opa_fail_on_warn` | Fail workflow on OPA warnings (not just denials) | `false` | false |
| `tflint_repo` | Public repo where tflint config is stored | `nuvibit/github-tflint-config` | false |
| `tflint_repo_config_path` | Path to tflint config in tflint_repo | `aws/.tflint.hcl` | false |
| `tflint_repo_ref` | Ref or branch of tflint_repo | `main` | false |
| `tflint_version` | Tflint version to use in github action | `latest` | false |
| `trivy_version` | Trivy version to use in github action | `latest` | false |
| `commit_user` | Username which should be used for commits by github action | `github-actions` | false |
| `commit_email` | Email which should be used for commits by github action | `noreply@github.com` | false |
| `concurrency_group` | Name of concurrency group to manage concurrent github action runs | Auto-generated | false |
| `default_branch` | Default branch name for terraform apply | `main` | false |

### Secrets [Terraform Stack Workflow]
| Name | Description | Required |
|------|-------------|----------|
| `GH_APP_ID` | GitHub App ID for enhanced authentication (replaces GITHUB_TOKEN) | true |
| `GH_APP_PRIVATE_KEY` | GitHub App private key for enhanced authentication | true |
| `TERRAFORM_MODULES_APP_ID` | GitHub App ID for accessing private Terraform modules | false |
| `TERRAFORM_MODULES_APP_PRIVATE_KEY` | GitHub App private key for accessing private modules | false |
| `TERRAFORM_REGISTRY_TOKEN` | Token for accessing private Terraform module registry | false |
<br>

### Usage [Terraform Stack Workflow - Static Checks Only]
*Perfect for teams using Terraform Cloud, Spacelift, or other IaC platforms*

```yaml
name: TERRAFORM STACK

on:
  pull_request:
    branches:
      - main
  push:
    branches:
      - main

jobs:
  terraform-stack:
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-stack.yml@v2
    with:
      enable_terraform_execution: false # (default) Run static checks only
      # Optional: disable specific quality gates
      # enable_terraform_fmt: false
      # enable_terraform_docs: false
      # enable_terraform_lint: false
      # enable_terraform_security: false
      tflint_repo_config_path: "aws/.tflint.hcl"
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
```

### Usage [Terraform Stack Workflow - Complete CI/CD]
*Full GitHub Actions pipeline with terraform plan/apply*

```yaml
name: TERRAFORM STACK

on:
  pull_request:
    branches:
      - main
  push:
    branches:
      - main
  workflow_dispatch:  # Enable manual triggers

jobs:
  terraform-stack:
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-stack.yml@v2
    with:
      enable_terraform_execution: true  # Enable complete CI/CD mode
      aws_oidc_role_arn: ${{ secrets.AWS_OIDC_ROLE_ARN }}
      default_branch: "main"
      tflint_repo_config_path: "aws/.tflint.hcl"
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
```

**Execution Behavior:**
- **Pull Requests**: Runs `terraform plan` (results in workflow summary)
- **Push to `main`**: Runs `terraform apply` with auto-approve
- **Manual Trigger on `main`**: Runs `terraform apply` with auto-approve
- **Manual Trigger on other branches**: Runs `terraform plan` for testing

### Usage [OpenTofu Stack Workflow - Complete CI/CD]
*OpenTofu with full CI/CD pipeline*
```yaml
name: OPENTOFU STACK

on:
  pull_request:
    branches:
      - main
  push:
    branches:
      - main

jobs:
  opentofu-stack:
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-stack.yml@v2
    with:
      use_opentofu: true
      enable_terraform_execution: true
      aws_oidc_role_arn: ${{ secrets.AWS_OIDC_ROLE_ARN }}
      terraform_version: "1.8.0"
      terraform_working_directory: "./infrastructure"
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
```

### Usage [Private Modules & Registry Example]
*Using private Terraform modules and private registry*

```yaml
name: TERRAFORM STACK

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  terraform-stack:
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-stack.yml@v2
    with:
      enable_terraform_execution: true
      terraform_modules_auth: "github-app"
      terraform_modules_github_owner: "your-org"
      terraform_registry_hostname: "registry.example.com"
      aws_oidc_role_arn: ${{ secrets.AWS_OIDC_ROLE_ARN }}
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
      TERRAFORM_MODULES_APP_ID: ${{ secrets.TERRAFORM_MODULES_APP_ID }}
      TERRAFORM_MODULES_APP_PRIVATE_KEY: ${{ secrets.TERRAFORM_MODULES_APP_PRIVATE_KEY }}
      TERRAFORM_REGISTRY_TOKEN: ${{ secrets.TERRAFORM_REGISTRY_TOKEN }}
```

### Usage [Dependency Lock File Enforcement]
*Only use provider versions that were committed and reviewed*

```yaml
jobs:
  terraform-stack:
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-stack.yml@v2
    with:
      enable_terraform_execution: true
      aws_oidc_role_arn: ${{ secrets.AWS_OIDC_ROLE_ARN }}
      enforce_lockfile: true
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
```

With `enforce_lockfile: true`, init runs with `-lockfile=readonly`. The workflow fails if `.terraform.lock.hcl` is not committed in `terraform_working_directory`, or if the committed lock file does not satisfy the configured provider constraints. Provider upgrades then happen locally (`terraform init -upgrade` or `tofu init -upgrade`) and go through a pull request like any other change.

**Lock file and runner platforms:**
Providers installed from the public registry record `zh:` checksums for all platforms, so a lock file created on macOS also works on Linux runners. Providers installed through a network or filesystem mirror only record `h1:` checksums for the local platform. In that case, add the runner platform explicitly before committing:

```bash
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
# or
tofu providers lock -platform=linux_amd64 -platform=darwin_arm64
```

### Usage [OPA Policy Validation Example]
*Enforce custom policies on Terraform plans*

```yaml
name: TERRAFORM STACK WITH OPA

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  terraform-stack:
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-stack.yml@v2
    with:
      enable_terraform_execution: true
      aws_oidc_role_arn: ${{ secrets.AWS_OIDC_ROLE_ARN }}
      
      # Enable OPA policy validation
      enable_opa_policy_check: true
      opa_policy_repo: "nuvibit/terraform-opa-policies"
      opa_policy_repo_ref: "main"
      
      # Select specific policies using patterns
      # Supports wildcards: aws/*.rego, aws/**/*.rego
      # Mix files and patterns: ["common.rego", "aws/*.rego", "security/encryption.rego"]
      opa_policy_repo_paths: '["aws/*.rego", "global/common.rego"]'
      
      # Optional: Fail on warnings (default is only denials)
      opa_fail_on_warn: false
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
```

**OPA Policy Path Patterns:**
- `"aws/*.rego"` - All .rego files in aws directory
- `"aws/**/*.rego"` - All .rego files in aws and subdirectories  
- `"global/common.rego"` - Specific file
- `'["common/*.rego", "aws/tagging.rego"]'` - Multiple patterns

**OPA Results:**
- **Denials**: Block terraform apply (workflow fails)
- **Warnings**: Informational only (unless `opa_fail_on_warn: true`)
- Results are displayed in the workflow summary

>## Workflow Trigger
* **Purpose**: Trigger dependent workflows in other repositories for stack orchestration
* **Target**: Infrastructure repositories with dependencies, multi-stack deployments
* This workflow enables automated triggering of workflows in other repositories within the same organization
* Perfect for implementing stack dependencies and sequential deployments
* Supports waiting for completion and failure propagation

### :white_check_mark: Features
* **Organization-Scoped**: Triggers workflows within the same GitHub organization
* **Sequential Orchestration**: Chain multiple terraform stacks with dependencies
* **Optional Monitoring**: Wait for triggered workflows to complete
* **Failure Propagation**: Optionally fail if dependent workflows fail
* **Custom Inputs**: Pass configuration to triggered workflows
* **Flexible Triggers**: Support for PR, push, or both events
* **GitHub App Authentication**: Secure, scoped authentication
* **Comprehensive Reporting**: Detailed status summaries in workflow results

### Workflow Steps
`Single Job - Parallel or Sequential Execution`
1. **Parse Configuration** - Load workflow trigger definitions
2. **Trigger Workflows** - Dispatch workflows to target repositories
3. **Monitor Completion** - (Optional) Wait for triggered workflows to finish
4. **Summary Report** - Display trigger status and results

### Inputs [Workflow Trigger]
| Name | Description | Default | Required |
|------|-------------|---------|----------|
| `github_runner` | Name of GitHub-hosted runner or self-hosted runner | `ubuntu-latest` | false |
| `trigger_on_event` | Trigger workflows on this event type (pull_request, push, both) | `push` | false |
| `trigger_workflows` | JSON array of workflows to trigger (see format below) | - | **true** |
| `wait_for_completion` | Wait for triggered workflows to complete before finishing | `false` | false |
| `fail_on_error` | Fail this workflow if any triggered workflow fails | `false` | false |
| `default_branch` | Default branch name for push event filtering | `main` | false |

### Secrets [Workflow Trigger]
| Name | Description | Required |
|------|-------------|----------|
| `GH_APP_ID` | GitHub App ID for organization-scoped authentication | **true** |
| `GH_APP_PRIVATE_KEY` | GitHub App private key | **true** |

### Trigger Configuration Format
```json
[
  {
    "repo": "repository-name",
    "workflow": "terraform.yml",
    "ref": "main",
    "inputs": {
      "custom_param": "value"
    }
  }
]
```

**Note**: `repo` is the repository name within your organization. The organization is automatically detected from the calling workflow.

### Usage [Basic Stack Dependency]
```yaml
name: Terraform Stack with Dependencies

on:
  pull_request:
    branches:
      - main
  push:
    branches:
      - main
  # required if this workflow needs to be triggered by a dependency
  workflow_dispatch:

jobs:
  terraform-stack:
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-stack.yml@v2
    with:
      enable_terraform_execution: true
      aws_oidc_role_arn: ${{ secrets.AWS_ROLE_ARN }}
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}

  # Trigger dependent workflows after successful terraform apply
  trigger-dependencies:
    needs: terraform-stack
    if: success()
    uses: nuvibit/github-terraform-workflows/.github/workflows/github-workflow-trigger.yml@v2
    with:
      trigger_on_event: push
      wait_for_completion: true
      fail_on_error: true
      trigger_workflows: |
        [
          {
            "repo": "dependent-stack-repo",
            "workflow": "terraform-stack.yml",
            "ref": "main"
          }
        ]
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
```

>## Terraform Module Test Workflow  
* **Purpose**: Automated testing and validation of reusable Terraform modules
* **Target**: Terraform module repositories, library development, module marketplaces
* This workflow runs comprehensive testing for Terraform modules using [Terratest](https://terratest.gruntwork.io/docs/getting-started/quick-start/)
* Includes format, documentation, lint, security, and integration testing
* Supports both Terraform and OpenTofu with OIDC authentication for secure cloud testing

### :white_check_mark: Features
* **OIDC Authentication**: Secure, keyless authentication with AWS using OpenID Connect
* **GitHub App Authentication**: Enhanced security with scoped tokens instead of GITHUB_TOKEN
* **Private Module Support**: Access private Terraform modules via GitHub App authentication
* **Private Registry Support**: Support for private Terraform module registries  
* **Matrix Testing**: Support for testing multiple Terraform/OpenTofu versions and provider combinations
* **Dynamic Provider Versions**: Automatic resolution of provider versions from requirements or latest versions
* **Quality Gates**: Format, docs, lint, and security checks before integration testing
* **Terratest Integration**: Comprehensive integration testing with Go-based Terratest framework
* **Workflow Summaries**: Detailed test results displayed in GitHub workflow summaries
* **Parallel Testing**: Configurable parallel test execution with `terratest_max_parallel`
* **Automated Formatting**: Auto-commits formatting and documentation changes
* **Comprehensive Reporting**: Detailed test summaries and workflow status in GitHub Actions

### Workflow Steps
`Sequential Pipeline - Each step depends on previous success`
1. **Terraform Format** - Code formatting with auto-commit to PR branch
2. **Terraform Docs** - Documentation generation for modules and submodules
3. **Terraform Lint** - Static code analysis with configurable TFLint rules
4. **Terraform Security** - Security scanning with Trivy on examples directory
5. **Terratest Config** - Dynamic matrix generation from configuration repository
6. **Terratest Run** - Integration testing with real infrastructure using OIDC
7. **Workflow Summary** - Centralized status reporting with visual indicators

### Inputs [Terraform Module Test Workflow]
| Name | Description | Default | Required |
|------|-------------|---------|----------|
| `github_runner` | Name of GitHub-hosted runner or self-hosted runner | `ubuntu-latest` | false |
| `use_opentofu` | Use OpenTofu instead of Terraform to format the code | `false` | false |
| `terraform_version` | Terraform version used for formatting and linting | `latest` | false |
| `terraform_requirements_file` | File where terraform requirements are defined | `main.tf` | false |
| `terraform_modules_auth` | Authentication method for private modules (none/github-app) | `none` | false |
| `terraform_modules_github_owner` | GitHub owner/organization name for private modules | `""` | false |
| `terraform_registry_hostname` | Hostname for terraform registry used to download providers | `registry.terraform.io` | false |
| `aws_default_region` | Default AWS region to use for Terratest | `eu-central-1` | false |
| `aws_oidc_role_arn` | AWS OIDC role ARN to assume for Terratest | `""` | **true** |
| `terratest_version` | Terratest version | `v0.48.0` | false |
| `terratest_path` | Path to terratest directory | `test` | false |
| `terratest_timeout_in_minutes` | Timeout for terratest runs in minutes | `60` | false |
| `terratest_max_parallel` | Maximum number of terratest runs that should run simultaneously | `1` | false |
| `terratest_config_repo` | Public repo where terratest matrix json is stored | `nuvibit/github-terratest-config` | false |
| `terratest_config_repo_ref` | Ref or branch of terratest_config_repo | `main` | false |
| `terratest_config_repo_path` | Path to terratest matrix json config in terratest_config_repo | `aws/matrix.json` | false |
| `tflint_repo` | Public repo where tflint config is stored | `nuvibit/github-tflint-config` | false |
| `tflint_repo_config_path` | Path to tflint config in tflint_repo | `aws/.tflint.hcl` | false |
| `tflint_repo_ref` | Ref or branch of tflint_repo | `main` | false |
| `tflint_version` | Tflint version to use | `latest` | false |
| `trivy_version` | Trivy version to use | `v0.61.1` | false |
| `commit_user` | Username which should be used for commits by github action | `github-actions` | false |
| `commit_email` | Email which should be used for commits by github action | `noreply@github.com` | false |
| `concurrency_group` | Name of concurrency group to manage concurrent github action runs | Auto-generated | false |

### Secrets [Terraform Module Test Workflow]
| Name | Description | Required |
|------|-------------|----------|
| `GH_APP_ID` | GitHub App ID for enhanced authentication (replaces GITHUB_TOKEN) | **true** |
| `GH_APP_PRIVATE_KEY` | GitHub App private key for enhanced authentication | **true** |
| `TERRAFORM_MODULES_APP_ID` | GitHub App ID for accessing private Terraform modules | false |
| `TERRAFORM_MODULES_APP_PRIVATE_KEY` | GitHub App private key for accessing private modules | false |
| `TERRAFORM_REGISTRY_TOKEN` | Token for accessing private Terraform module registry | false |
| `SPACELIFT_API_KEY_ENDPOINT` | Spacelift API endpoint for integration testing | false |
| `SPACELIFT_API_KEY_ID` | Spacelift API key ID for authentication | false |
| `SPACELIFT_API_KEY_SECRET` | Spacelift API key secret for authentication | false |
| `GH_PROVIDER_TOKEN` | GitHub Token for GitHub Terraform provider | false |
| `GH_PROVIDER_APP_ID` | GitHub App ID for GitHub Terraform provider | false |
| `GH_PROVIDER_PRIVATE_KEY` | GitHub App private key for GitHub Terraform provider | false |

**Note**: This workflow uses **OIDC authentication** with AWS, eliminating the need for long-lived AWS credentials. Configure your AWS OIDC provider and specify the role ARN in `aws_oidc_role_arn`.

### Usage [Terraform Module Test Workflow]
```yaml
name: TERRAFORM MODULE TEST

on:
  pull_request:
    branches:
      - main

jobs:
  terraform-module-test:
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-module-test.yml@v2
    with:
      # Required: AWS OIDC role for secure authentication
      aws_oidc_role_arn: ${{ vars.AWS_OIDC_ROLE_ARN }}
      
      # Optional: Customize linting configuration
      tflint_repo: "nuvibit/github-tflint-config"
      tflint_repo_config_path: "aws/.tflint.hcl"
      
      # Optional: Customize testing configuration
      terratest_version: "v0.48.0"
      terratest_max_parallel: 2
      terratest_timeout_in_minutes: 60
      
      # Optional: Use OpenTofu instead of Terraform
      # use_opentofu: true
      # terraform_version: "1.8.0"
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
      # Optional: For Spacelift integration
      SPACELIFT_API_KEY_ENDPOINT: ${{ secrets.SPACELIFT_API_KEY_ENDPOINT }}
      SPACELIFT_API_KEY_ID: ${{ secrets.SPACELIFT_API_KEY_ID }}
      SPACELIFT_API_KEY_SECRET: ${{ secrets.SPACELIFT_API_KEY_SECRET }}
```

### Usage [OpenTofu Module Test Workflow]
```yaml
name: OPENTOFU MODULE TEST

on:
  pull_request:
    branches:
      - main

jobs:
  opentofu-module-test:
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-module-test.yml@v2
    with:
      use_opentofu: true
      terraform_version: "1.8.0"
      aws_oidc_role_arn: ${{ vars.AWS_OIDC_ROLE_ARN }}
      tflint_repo: "nuvibit/github-tflint-config"
      tflint_repo_config_path: "aws/.tflint.hcl"
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
```

>## Terraform Module Release Workflow
* **Purpose**: Automated versioning and releasing of Terraform modules
* **Target**: Terraform module repositories, library maintenance, version management
* This workflow automatically releases Terraform modules with [semantic versioning](https://github.com/semantic-release/semantic-release#-semantic-release)  
* Integrates with conventional commit standards
* Manages branch protection and changelog generation

### :white_check_mark: Features
* **Semantic Versioning**: Automated version bumping based on commit messages
* **Changelog Generation**: Automatic changelog updates
* **Branch Protection**: Temporary bypass for release commits
* **GitHub Releases**: Automated release creation with tags
* **Conventional Commits**: Follows conventional commit standards

### Workflow Steps
`On Push to Main Branch`
1. **Checkout** - Repository checkout
2. **Branch Protection Toggle** - Temporarily disable if enabled
3. **Semantic Release** - Analyze commits and create release
4. **Branch Protection Restore** - Re-enable branch protection

### Inputs [Terraform Module Release Workflow]
| Name | Description | Default | Required |
|------|-------------|---------|----------|
| `github_runner` | Name of GitHub-hosted runner or self-hosted runner | `ubuntu-latest` | false |
| `semantic_version` | Specify version range for semantic-release | `18.0.0` | false |
| `semantic_release_config` | Shareable config to create release of Terraform Modules | `@nuvibit/github-terraform-semantic-release-config` | false |
| `release_branch` | Name of branch on which Terraform Module release should happen | `main` | false |
| `concurrency_group` | Name of concurrency group to manage concurrent github action runs | Auto-generated | false |

### Secrets [Terraform Module Release Workflow]
| Name | Description | Required |
|------|-------------|----------|
| `GH_APP_ID` | GitHub App ID for enhanced authentication (replaces GITHUB_TOKEN) | **true** |
| `GH_APP_PRIVATE_KEY` | GitHub App private key for enhanced authentication | **true** |

### Outputs [Terraform Module Release Workflow]
| Name | Description |
|------|-------------|
| `new_release_published` | `true` when a new release was published, otherwise `false` |
| `new_release_version` | Version of the new release (e.g. `1.2.3`), empty when no release was published |
| `new_release_git_tag` | Git tag of the new release (e.g. `v1.2.3`), empty when no release was published |

### Usage [Terraform Module Release Workflow]
```yaml
name: TERRAFORM MODULE RELEASE

on:
  push:
    branches:
      - main

jobs:
  terraform-module-release:
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-module-release.yml@v2
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
```

### Usage [Complete Module Workflow - Test + Release]
```yaml
name: TERRAFORM MODULE

on:
  pull_request:
    branches:
      - main
  push:
    branches:
      - main

jobs:
  terraform-module-test:
    if: ${{ github.event_name == 'pull_request' }}
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-module-test.yml@v2
    with:
      aws_oidc_role_arn: ${{ vars.AWS_OIDC_ROLE_ARN }}
      tflint_repo: "nuvibit/github-tflint-config"
      tflint_repo_config_path: "aws/.tflint.hcl"
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
      # spacelift credentials used to test spacelift administration
      SPACELIFT_API_KEY_ENDPOINT: ${{ secrets.SPACELIFT_API_KEY_ENDPOINT }}
      SPACELIFT_API_KEY_ID: ${{ secrets.SPACELIFT_API_KEY_ID }}
      SPACELIFT_API_KEY_SECRET: ${{ secrets.SPACELIFT_API_KEY_SECRET }}

  terraform-module-release:
    if: ${{ github.event_name == 'push' }}
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-module-release.yml@v2
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}
```


>## NTC Registry Publish Workflow
* **Purpose**: Publish a released NTC module version to the NTC Registry
* **Target**: Nuvibit Terraform Collection (NTC) module repositories
* Runs after the [Terraform Module Release Workflow](#terraform-module-release-workflow) when a new release was published
* Uploads the release archive to the S3 archive bucket of every registry target, authenticated with GitHub OIDC

### :white_check_mark: Features
* **Immutable versions**: Every upload is a conditional create (`If-None-Match: *`), so a published version is never replaced
* **Safe re-runs**: A version that already exists is reported as `already published` instead of failing the run
* **One archive for all targets**: The archive is built once and the same bytes, checked by SHA-256, go to every target
* **Release tags only**: The tag must exist and be reachable from the release branch
* **Registry rules enforced before upload**: Module name (reserved `ntc-` prefix), provider and semantic version are validated, and the archive must have `.tf` files at its root

### Workflow Steps
`After a new release on the release branch`
1. **Validate Registry Targets** - Check the targets JSON
2. **Build Archive** - Derive name, provider and version, validate them and the tag, run `git archive --format=zip <tag>`
3. **Publish** (one job per target) - Assume the target's publisher role and upload to `modules/nuvibit/<name>/<provider>/<version>.zip`

Name and provider come from the repository name `terraform-<provider>-<name>` (e.g. `terraform-aws-ntc-route53` becomes `ntc-route53` / `aws`), the version is the git tag without a leading `v`.

### Inputs [NTC Registry Publish Workflow]
| Name | Description | Default | Required |
|------|-------------|---------|----------|
| `github_runner` | Name of GitHub-hosted runner or self-hosted runner | `ubuntu-latest` | false |
| `git_tag` | Git tag of the release to publish | | **true** |
| `registry_targets` | JSON array of registry targets (see below) | | **true** |
| `release_branch` | Branch the release tag must be reachable from | `main` | false |
| `module_name` | Override the module name derived from the repository name | | false |
| `module_provider` | Override the module provider derived from the repository name | | false |

### Registry Targets Format
```json
[
  {
    "name": "registry-prod",
    "aws_region": "eu-central-1",
    "role_arn": "arn:aws:iam::111111111111:role/example-oidc-ntc-registry-publisher-role",
    "bucket": "example-ntc-registry-111111111111"
  }
]
```
Keep the targets in an organization or repository variable and pass them in, so a new registry environment does not need a change in every module repository. Each target's publisher role must trust the calling repository's OIDC subject `repo:<owner>/<repo>:ref:refs/heads/<release_branch>`.

### Usage [NTC Registry Publish Workflow]
```yaml
name: TERRAFORM MODULE

on:
  push:
    branches:
      - main

permissions:
  contents: read
  id-token: write

jobs:
  terraform-module-release:
    uses: nuvibit/github-terraform-workflows/.github/workflows/terraform-module-release.yml@v2
    secrets:
      GH_APP_ID: ${{ secrets.GH_APP_ID }}
      GH_APP_PRIVATE_KEY: ${{ secrets.GH_APP_PRIVATE_KEY }}

  ntc-registry-publish:
    needs: terraform-module-release
    if: ${{ needs.terraform-module-release.outputs.new_release_published == 'true' }}
    uses: nuvibit/github-terraform-workflows/.github/workflows/ntc-registry-publish.yml@v2
    with:
      git_tag: ${{ needs.terraform-module-release.outputs.new_release_git_tag }}
      registry_targets: ${{ vars.NTC_REGISTRY_TARGETS }}
```

<!-- AUTHORS -->
## Authors
This collection is maintained by [Nuvibit](https://nuvibit.com) with help from [these amazing contributors](https://github.com/nuvibit/github-terraform-workflows/graphs/contributors)

<!-- LICENSE -->
## License
This collection is licensed under Apache 2.0
<br />
See [LICENSE](https://github.com/nuvibit/github-terraform-workflows/tree/master/LICENSE) for full details

<!-- COPYRIGHT -->
<br />
<br />
<p align="center">Copyright &copy; Nuvibit AG</p>