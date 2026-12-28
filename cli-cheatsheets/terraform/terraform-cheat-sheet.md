# Terraform Cheat Sheet

Everyday Terraform commands and configuration, with the common form next to the most useful options and variations. **[View the styled version](https://rman90.github.io/playbooks/cli-cheatsheets/terraform/terraform-cheat-sheet.html)** on GitHub Pages.

## Contents

- [Part 1: Core workflow](#part-1-core-workflow)
  - [1. Install and get started](#1-install-and-get-started)
  - [2. init: providers, modules and backends](#2-init-providers-modules-and-backends)
  - [3. Format, validate and test](#3-format-validate-and-test)
  - [4. plan and apply](#4-plan-and-apply)
  - [5. destroy](#5-destroy)
- [Part 2: State, environments and troubleshooting](#part-2-state-environments-and-troubleshooting)
  - [6. Inspect and change state](#6-inspect-and-change-state)
  - [7. Import, move and remove resources](#7-import-move-and-remove-resources)
  - [8. Workspaces and backends](#8-workspaces-and-backends)
  - [9. Environment variables and shells](#9-environment-variables-and-shells)
  - [10. Common errors and fixes](#10-common-errors-and-fixes)
- [Part 3: Writing configuration](#part-3-writing-configuration)
  - [11. Variables, locals and outputs](#11-variables-locals-and-outputs)
  - [12. Resources, data sources and meta-arguments](#12-resources-data-sources-and-meta-arguments)
  - [13. Providers, versions and modules](#13-providers-versions-and-modules)
  - [14. Expressions and functions](#14-expressions-and-functions)
  - [15. Tests and checks](#15-tests-and-checks)
  - [16. Best practices and documentation](#16-best-practices-and-documentation)

---

## Part 1: Core workflow

*Install, init, format and validate, plan, apply, destroy*

### 1. Install and get started

> **The core loop** — write your **.tf** files, then:
> 1. `terraform init` once per folder, and again after adding a provider, module or backend
> 2. `terraform fmt` and `terraform validate` to tidy and check the code
> 3. `terraform plan -out=tfplan` to preview the changes
> 4. `terraform apply tfplan` to make exactly those changes
>
> Terraform keeps a **state** file that records what it manages, and compares it with your code and the real infrastructure to work out each plan. OpenTofu, the open-source fork, accepts the same core commands with `tofu` in place of `terraform`.

| Action | Command | More options |
| --- | --- | --- |
| Install on Windows | `winget install --id Hashicorp.Terraform -e`<br><sub>open a new terminal afterwards so terraform is on the PATH</sub> | `winget upgrade --id Hashicorp.Terraform -e`<br><sub>update it later</sub> |
| Install on Linux | `sudo apt install terraform`<br><sub>Ubuntu/Debian, after adding HashiCorp's apt repository (see the install docs)</sub> | `sudo dnf install terraform`<br><sub>RHEL/Fedora, after adding HashiCorp's repository</sub> |
| Check the version | `terraform version`<br><sub>inside a project it also lists provider versions</sub> | `terraform version -json` |
| Help for any command | `terraform -help` | `terraform plan -help`<br><sub>every option for one command</sub> |
| Run against another folder | `terraform -chdir=envs/prod plan`<br><sub>-chdir goes before the command</sub> |   |
| Tab completion | `terraform -install-autocomplete`<br><sub>bash and zsh only; restart the shell afterwards</sub> | `terraform -uninstall-autocomplete` |
| Sign in to HCP Terraform | `terraform login`<br><sub>saves an API token for app.terraform.io</sub> | `terraform logout` |

### 2. init: providers, modules and backends

| Action | Command | More options |
| --- | --- | --- |
| Prepare a folder | `terraform init`<br><sub>downloads providers and modules and sets up the backend</sub> | `terraform init -input=false`<br><sub>no prompts, for scripts and CI</sub> |
| Upgrade providers and modules | `terraform init -upgrade`<br><sub>newest versions your constraints allow; updates the lock file</sub> |   |
| Pass backend settings at init | `terraform init -backend-config=prod.s3.tfbackend`<br><sub>keeps per-environment settings out of the code</sub> | `terraform init -backend-config="key=prod/terraform.tfstate"`<br><sub>one setting at a time</sub> |
| You changed the backend settings | `terraform init -migrate-state`<br><sub>copies the existing state to the new backend</sub> | `terraform init -reconfigure`<br><sub>starts fresh with the new backend; state is not copied</sub> |
| Init without a backend (CI checks) | `terraform init -backend=false`<br><sub>enough for validate; no state access needed</sub> |   |
| Don't touch the lock file | `terraform init -lockfile=readonly`<br><sub>verifies checksums but never changes .terraform.lock.hcl</sub> |   |
| Lock providers for every platform your team uses | `terraform providers lock -platform=windows_amd64 -platform=linux_amd64 -platform=darwin_arm64`<br><sub>then commit .terraform.lock.hcl</sub> |   |
| Which providers and modules are used | `terraform providers` | `terraform modules`<br><sub>every module with its source and version</sub> |
| Download or update modules only | `terraform get` | `terraform get -update` |
| Copy providers for offline machines | `terraform providers mirror ./mirror`<br><sub>for machines without internet access</sub> |   |

### 3. Format, validate and test

| Action | Command | More options |
| --- | --- | --- |
| Format the files in this folder | `terraform fmt` | `terraform fmt -recursive`<br><sub>subfolders too</sub> |
| Check formatting without changing files | `terraform fmt -check -recursive`<br><sub>non-zero exit code if anything needs formatting; good for CI</sub> | `terraform fmt -check -diff`<br><sub>show what would change</sub> |
| Check the code is valid | `terraform validate`<br><sub>syntax, references and types; run init first</sub> | `terraform validate -json`<br><sub>machine-readable results</sub> |
| Run the tests | `terraform test`<br><sub>runs the .tftest.hcl files in the folder and in tests/</sub> | `terraform test -filter=tests/validations.tftest.hcl`<br><sub>one test file</sub> |
| Lint and security-scan the code | `tflint`<br><sub>third-party linter; catches provider-specific mistakes</sub> | `trivy config .`<br>`checkov -d .`<br><sub>third-party security scanners</sub> |

### 4. plan and apply

> **Read the plan before you apply** — `+` create · `~` update in place · `-` destroy · `-/+` destroy, then create a replacement · `+/-` create the replacement first · `<=` read a data source. Stop and check any destroy or replace you didn't expect: the plan marks the argument that caused it with **# forces replacement**. Saving the plan with -out and applying that file means Terraform makes exactly the changes you reviewed.

**Plan**

| Action | Command | More options |
| --- | --- | --- |
| Preview the changes | `terraform plan` | `terraform plan -out=tfplan`<br><sub>save the plan to apply later</sub> |
| Set variables for this run | `terraform plan -var="region=us-east-1"`<br><sub>repeat -var for more</sub> | `terraform plan -var-file=prod.tfvars`<br><sub>load values from a file</sub> |
| See changes made outside Terraform (drift) | `terraform plan -refresh-only`<br><sub>compares state with the real resources</sub> | `terraform apply -refresh-only`<br><sub>saves the real values into state; replaces terraform refresh</sub> |
| Faster plan without checking real resources | `terraform plan -refresh=false`<br><sub>can miss drift; use with care</sub> |   |
| Plan just one resource | `terraform plan -target=aws_instance.web`<br><sub>emergencies only; Terraform warns the plan may be incomplete</sub> |   |
| Exit code for scripts and CI | `terraform plan -detailed-exitcode`<br><sub>0 = no changes, 1 = error, 2 = changes to apply</sub> | `terraform plan -input=false -no-color`<br><sub>no prompts or colour codes in logs</sub> |
| Read a saved plan | `terraform show tfplan` | `terraform show -json tfplan`<br><sub>JSON for policy and review tools</sub> |

**Apply**

| Action | Command | More options |
| --- | --- | --- |
| Apply a saved plan | `terraform apply tfplan`<br><sub>applies exactly what you reviewed, without asking again</sub> |   |
| Plan and apply in one step | `terraform apply`<br><sub>shows the plan and waits for you to type yes</sub> | `terraform apply -auto-approve`<br><sub>skips the prompt: automation only</sub> |
| Replace (re-create) a resource | `terraform apply -replace=aws_instance.web`<br><sub>replaces the deprecated terraform taint</sub> | `terraform plan -replace=aws_instance.web`<br><sub>preview it first</sub> |
| Wait for a state lock instead of failing | `terraform apply -lock-timeout=5m` |   |
| Fewer changes at the same time | `terraform apply -parallelism=5`<br><sub>default 10; helps with API rate limits</sub> |   |

### 5. destroy

| Action | Code or command | More options |
| --- | --- | --- |
| Preview a destroy | `terraform plan -destroy` | `terraform plan -destroy -out=destroy.tfplan`<br><sub>review it, then terraform apply destroy.tfplan</sub> |
| Destroy everything in this configuration | `terraform destroy`<br><sub>lists what will go and asks for yes</sub> | `terraform apply -destroy`<br><sub>the same thing</sub> |
| Destroy one resource | `terraform destroy -target=aws_instance.web`<br><sub>anything that depends on it is destroyed too</sub> |   |
| Stop a resource from ever being destroyed | <code>lifecycle {<br>&nbsp;&nbsp;prevent&#95;destroy = true<br>}</code><br><sub>inside the resource block; any plan that would destroy it fails</sub> |   |
| Stop managing a resource but keep it | `removed block`<br><sub>see section 7</sub> | `terraform state rm aws_instance.web`<br><sub>the older way, with no plan</sub> |

> **Files to know**
>
> `*.tf` → your code  
> `terraform.tfvars`, `*.auto.tfvars` → variable values, loaded automatically  
> `.terraform.lock.hcl` → provider versions and checksums: commit it  
> `.terraform/` → downloaded providers and modules: don't commit  
> `terraform.tfstate` → the state: never commit it; it can contain secrets

> **Keep these out of Git (.gitignore)**
>
> `.terraform/`  
> `*.tfstate` and `*.tfstate.*`  
> `.terraform.tfstate.lock.info`  
> saved plan files (`tfplan`)  
> `crash.log`  
> .tfvars files that hold secrets

---

## Part 2: State, environments and troubleshooting

*State commands, importing and refactoring, workspaces and backends, environment variables and shells, and common errors.*

### 6. Inspect and change state

> **State is Terraform's record of what it manages** — it links each resource in your code to a real object. Keep it in a remote backend with locking, never edit the file by hand, and back it up with `terraform state pull > backup.tfstate` before any command that changes it. Prefer the import, moved and removed blocks in section 7: unlike state commands, they show up in the plan and in code review.

**Look at state**

| Action | Command | More options |
| --- | --- | --- |
| List everything Terraform manages | `terraform state list` | `terraform state list module.network`<br><sub>filter by address</sub> |
| Details of one resource | `terraform state show aws_instance.web` | `terraform state show 'aws_instance.web["a"]'`<br><sub>quote addresses with brackets; PowerShell needs extra escaping (section 9)</sub> |
| Show the outputs | `terraform output` | `terraform output -json`<br><sub>shows sensitive values in plain text</sub> |
| One output, for a script | `terraform output -raw db_endpoint`<br><sub>no quotes; strings, numbers and booleans only</sub> |   |
| Everything in the state, readable | `terraform show` | `terraform show -json`<br><sub>full detail for scripts</sub> |
| Draw the dependency graph | `terraform graph -type=plan \| dot -Tsvg > graph.svg`<br><sub>needs Graphviz installed</sub> |   |

**Change state (back it up first)**

| Action | Command | More options |
| --- | --- | --- |
| Back up the state | `terraform state pull > backup.tfstate`<br><sub>works with any backend</sub> |   |
| Rename or move a resource | `terraform state mv aws_instance.web aws_instance.app`<br><sub>a moved block is safer: it goes through the plan</sub> | `terraform state mv -dry-run aws_instance.web aws_instance.app`<br><sub>show what would move</sub> |
| Stop managing a resource (it keeps running) | `terraform state rm aws_instance.web`<br><sub>the real resource is not destroyed</sub> | `terraform state rm -dry-run aws_instance.web` |
| Change a provider's source address | `terraform state replace-provider hashicorp/aws registry.example.com/acme/aws` |   |
| Overwrite the remote state | `terraform state push backup.tfstate`<br><sub>dangerous last resort: replaces the remote copy</sub> |   |
| Release a stuck lock | `terraform force-unlock LOCK_ID`<br><sub>the ID is in the error; only if nobody else is running Terraform</sub> |   |
| Mark a resource for re-creation (old way) | `terraform taint aws_instance.web`<br><sub>deprecated: use terraform apply -replace</sub> | `terraform untaint aws_instance.web` |

### 7. Import, move and remove resources

> **Use blocks, not commands** — import, moved and removed blocks go in your .tf files, appear in `terraform plan`, and get reviewed like any other change. After the apply you can delete import blocks; keep moved blocks in shared modules so everyone else's state moves too.

**Bring existing resources under Terraform**

| Action | Code or command | More options |
| --- | --- | --- |
| Import one resource | <code>import {<br>&nbsp;&nbsp;to = aws&#95;instance.web<br>&nbsp;&nbsp;id = "i-0abc1234"<br>}</code><br><sub>then terraform plan; the import happens on apply</sub> |   |
| Write the resource code for you | `terraform plan -generate-config-out=generated.tf`<br><sub>experimental; for import blocks with no resource block yet. The file must not exist; review it before applying</sub> |   |
| Import many at once | <code>import {<br>&nbsp;&nbsp;for&#95;each = var.instance&#95;ids<br>&nbsp;&nbsp;to &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= aws&#95;instance.web&#91;each.key&#93;<br>&nbsp;&nbsp;id &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= each.value<br>}</code><br><sub>for_each takes a map or a set of strings</sub> |   |
| Find unmanaged resources to import | `terraform query`<br><sub>runs the list blocks in your .tfquery.hcl files</sub> | `terraform query -generate-config-out=to-import.tf`<br><sub>writes import and resource blocks for what it finds</sub> |
| Command-line import (older) | `terraform import aws_instance.web i-0abc1234`<br><sub>write the resource block first; no plan preview</sub> |   |

**Refactor without destroying**

| Action | Code or command | More options |
| --- | --- | --- |
| Rename a resource | <code>moved {<br>&nbsp;&nbsp;from = aws&#95;instance.web<br>&nbsp;&nbsp;to &nbsp;&nbsp;= aws&#95;instance.app<br>}</code><br><sub>the plan shows a move instead of destroy and create</sub> |   |
| Move a resource into a module | <code>moved {<br>&nbsp;&nbsp;from = aws&#95;instance.web<br>&nbsp;&nbsp;to &nbsp;&nbsp;= module.app.aws&#95;instance.web<br>}</code> |   |
| Switch from count to for_each | <code>moved {<br>&nbsp;&nbsp;from = aws&#95;instance.web&#91;0&#93;<br>&nbsp;&nbsp;to &nbsp;&nbsp;= aws&#95;instance.web&#91;"a"&#93;<br>}</code> |   |
| Stop managing a resource but keep it | <code>removed {<br>&nbsp;&nbsp;from = aws&#95;instance.web<br>&nbsp;&nbsp;lifecycle {<br>&nbsp;&nbsp;&nbsp;&nbsp;destroy = false<br>&nbsp;&nbsp;}<br>}</code><br><sub>delete the resource block at the same time</sub> |   |

### 8. Workspaces and backends

> **Workspaces or separate folders?** — workspaces give one configuration several state files, which suits short-lived copies such as dev or test. For production, many teams use a separate folder or backend key per environment, so prod gets its own settings, credentials and plan. `terraform.workspace` gives the current workspace name in code.

**Workspaces**

| Action | Code or command | More options |
| --- | --- | --- |
| Which workspace am I in? | `terraform workspace show` | `terraform workspace list` |
| Create a workspace | `terraform workspace new dev`<br><sub>creates it and switches to it</sub> |   |
| Switch workspace | `terraform workspace select dev` | `terraform workspace select -or-create dev`<br><sub>creates it if it doesn't exist</sub> |
| Delete a workspace | `terraform workspace delete dev`<br><sub>switch away first; it must not be tracking resources</sub> | `terraform workspace delete -force dev`<br><sub>deletes it anyway; Terraform loses track of its resources</sub> |
| Use the workspace name in code | `name = "web-${terraform.workspace}"` |   |

**Backends: where the state lives**

| Action | Code or command | More options |
| --- | --- | --- |
| Amazon S3, with locking | <code>terraform {<br>&nbsp;&nbsp;backend "s3" {<br>&nbsp;&nbsp;&nbsp;&nbsp;bucket &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= "acme-tfstate"<br>&nbsp;&nbsp;&nbsp;&nbsp;key &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= "prod/terraform.tfstate"<br>&nbsp;&nbsp;&nbsp;&nbsp;region &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= "us-east-1"<br>&nbsp;&nbsp;&nbsp;&nbsp;use&#95;lockfile = true<br>&nbsp;&nbsp;}<br>}</code><br><sub>use_lockfile turns on S3 locking; DynamoDB locking is deprecated. Turn on bucket versioning</sub> |   |
| Azure Storage | <code>terraform {<br>&nbsp;&nbsp;backend "azurerm" {<br>&nbsp;&nbsp;&nbsp;&nbsp;use&#95;cli &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= true<br>&nbsp;&nbsp;&nbsp;&nbsp;use&#95;azuread&#95;auth &nbsp;&nbsp;&nbsp;&nbsp;= true<br>&nbsp;&nbsp;&nbsp;&nbsp;storage&#95;account&#95;name = "acmetfstate"<br>&nbsp;&nbsp;&nbsp;&nbsp;container&#95;name &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= "tfstate"<br>&nbsp;&nbsp;&nbsp;&nbsp;key &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= "prod.tfstate"<br>&nbsp;&nbsp;}<br>}</code><br><sub>signs in with az login; locking is built in</sub> |   |
| HCP Terraform | <code>terraform {<br>&nbsp;&nbsp;cloud {<br>&nbsp;&nbsp;&nbsp;&nbsp;organization = "acme"<br>&nbsp;&nbsp;&nbsp;&nbsp;workspaces {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name = "prod"<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;}<br>}</code><br><sub>run terraform login first</sub> |   |
| Keep backend settings out of the code | <code>terraform {<br>&nbsp;&nbsp;backend "s3" {}<br>}</code><br><sub>then terraform init -backend-config=prod.s3.tfbackend</sub> |   |
| Move state to a new backend | `terraform init -migrate-state`<br><sub>after changing the backend block</sub> |   |

### 9. Environment variables and shells

> **These last until you close the terminal** — to keep one, add it to ~/.bashrc, or in PowerShell to the file that `$PROFILE` points to. On Windows, Terraform's CLI settings file is %APPDATA%\terraform.rc.

**Logging and debugging**

| Action | Bash / Linux / macOS | PowerShell |
| --- | --- | --- |
| Turn on detailed logs | `export TF_LOG=DEBUG`<br><sub>levels: TRACE, DEBUG, INFO, WARN, ERROR or JSON</sub> | `$env:TF_LOG = "DEBUG"` |
| Save the log to a file | `export TF_LOG_PATH=terraform.log`<br><sub>TF_LOG must be set too</sub> | `$env:TF_LOG_PATH = "terraform.log"` |
| Logs from providers only | `export TF_LOG_PROVIDER=DEBUG`<br><sub>TF_LOG_CORE for Terraform itself</sub> | `$env:TF_LOG_PROVIDER = "DEBUG"` |
| Turn logging off | `unset TF_LOG TF_LOG_PATH` | `Remove-Item Env:TF_LOG, Env:TF_LOG_PATH` |

**Variables and defaults**

| Action | Bash / Linux / macOS | PowerShell |
| --- | --- | --- |
| Set a Terraform variable | `export TF_VAR_region=us-east-1`<br><sub>sets var.region; -var and .tfvars files win over it</sub> | `$env:TF_VAR_region = "us-east-1"` |
| Default options for a command | `export TF_CLI_ARGS_plan="-parallelism=5"`<br><sub>also TF_CLI_ARGS_apply and so on</sub> | `$env:TF_CLI_ARGS_plan = "-parallelism=5"` |
| Running in CI or scripts | `export TF_IN_AUTOMATION=1`<br>`export TF_INPUT=0`<br><sub>shorter output and no prompts</sub> | `$env:TF_IN_AUTOMATION = "1"`<br>`$env:TF_INPUT = "0"` |
| Share downloaded providers between projects | `export TF_PLUGIN_CACHE_DIR="$HOME/.terraform.d/plugin-cache"`<br><sub>faster terraform init</sub> | `$env:TF_PLUGIN_CACHE_DIR = "$env:APPDATA\terraform.d\plugin-cache"` |
| Use a workspace without selecting it | `export TF_WORKSPACE=dev` | `$env:TF_WORKSPACE = "dev"` |

**Cloud sign-in for providers**

| Action | Bash / Linux / macOS | PowerShell |
| --- | --- | --- |
| AWS: use a named profile | `export AWS_PROFILE=prod`<br><sub>set up with aws configure or aws sso login</sub> | `$env:AWS_PROFILE = "prod"` |
| Azure: use your Azure CLI login | `az login`<br>`export ARM_SUBSCRIPTION_ID=<subscription-id>`<br><sub>the azurerm provider also needs the subscription ID</sub> | `az login`<br>`$env:ARM_SUBSCRIPTION_ID = "<subscription-id>"` |

**Quoting and line breaks**

| Action | Bash / Linux / macOS | PowerShell |
| --- | --- | --- |
| Address with brackets | `terraform state show 'aws_instance.web["a"]'` | `terraform state show 'aws_instance.web[\"a\"]'`<br><sub>Windows PowerShell 5.1; in PowerShell 7.3 or later use the Bash form</sub> |
| Lists, maps or tricky quoting | `terraform plan -var-file=prod.tfvars`<br><sub>put complex values in a .tfvars file instead of -var</sub> | `terraform plan -var-file=prod.tfvars` |
| Split a long command over lines | <code>terraform plan &#92;<br>&nbsp;&nbsp;-var-file=prod.tfvars &#92;<br>&nbsp;&nbsp;-out=tfplan</code> | <code>terraform plan &#96;<br>&nbsp;&nbsp;-var-file=prod.tfvars &#96;<br>&nbsp;&nbsp;-out=tfplan</code> |

### 10. Common errors and fixes

| You see | Try | Also |
| --- | --- | --- |
| Error acquiring the state lock | `terraform force-unlock LOCK_ID`<br><sub>only if the run that took the lock has really stopped</sub> | `terraform plan -lock-timeout=5m`<br><sub>or wait for the running job to finish</sub> |
| Inconsistent dependency lock file | `terraform init -upgrade`<br><sub>after adding a provider or changing its version</sub> | `terraform providers lock -platform=linux_amd64`<br><sub>a CI machine needs checksums for its own platform</sub> |
| Backend configuration changed | `terraform init -migrate-state`<br><sub>keeps the existing state</sub> | `terraform init -reconfigure`<br><sub>starts over without copying state</sub> |
| Module not installed | `terraform init` | `terraform get -update`<br><sub>after changing a module's source or version</sub> |
| No value for required variable | `terraform plan -var-file=prod.tfvars`<br><sub>or set TF_VAR_name, or give the variable a default</sub> |   |
| Unsupported Terraform Core version | `terraform version`<br><sub>compare with required_version in the code</sub> | `winget upgrade --id Hashicorp.Terraform -e`<br><sub>update Terraform on Windows</sub> |
| The resource already exists | <code>import {<br>&nbsp;&nbsp;to = aws&#95;s3&#95;bucket.logs<br>&nbsp;&nbsp;id = "acme-logs"<br>}</code><br><sub>adopt the existing resource instead of creating it</sub> |   |
| Plan wants to replace something (-/+) | `terraform plan`<br><sub>find '# forces replacement' next to the argument that changed</sub> | `moved block`<br><sub>if you renamed it, add a moved block (section 7)</sub> |
| Changes keep appearing that you didn't make | `terraform plan -refresh-only`<br><sub>shows drift made outside Terraform</sub> | <code>lifecycle {<br>&nbsp;&nbsp;ignore&#95;changes = &#91;tags&#93;<br>}</code><br><sub>ignore an argument another tool manages</sub> |
| A crash or a confusing error | `export TF_LOG=DEBUG`<br><sub>re-run and read the log; PowerShell: $env:TF_LOG = "DEBUG"</sub> | `crash.log`<br><sub>written to the folder if Terraform itself crashes</sub> |

> **Safe state routine**
>
> 1. terraform state pull > backup.tfstate  
> 2. run the state command  
> 3. terraform plan should show no unexpected changes  
> 4. keep the backup until you're sure

> **Where to get help**
>
> terraform -help → every command  
> terraform plan -help → options for one command  
> terraform console → test expressions  
> registry.terraform.io → provider and module docs

---

## Part 3: Writing configuration

*Variables and outputs, resources and meta-arguments, providers and modules, expressions and functions, tests, and best practices.*

### 11. Variables, locals and outputs

> **Where variable values come from**, highest priority first: `-var` and `-var-file` on the command line (later ones win) → `*.auto.tfvars` files → `terraform.tfvars` → `TF_VAR_` environment variables → the variable's default. Terraform asks for any required variable that still has no value.

| Action | In your .tf files | More options |
| --- | --- | --- |
| Declare a variable | <code>variable "region" {<br>&nbsp;&nbsp;type &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= string<br>&nbsp;&nbsp;description = "AWS region"<br>&nbsp;&nbsp;default &nbsp;&nbsp;&nbsp;&nbsp;= "us-east-1"<br>}</code> | `var.region`<br><sub>how you use it</sub> |
| A secret value | <code>variable "db&#95;password" {<br>&nbsp;&nbsp;type &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= string<br>&nbsp;&nbsp;sensitive = true<br>}</code> | `ephemeral = true`<br><sub>sensitive only hides the value on screen; it is still saved in state. ephemeral keeps it out of state and plan files, but only works where ephemeral values are allowed</sub> |
| Reject bad values | <code>variable "env" {<br>&nbsp;&nbsp;type = string<br>&nbsp;&nbsp;validation {<br>&nbsp;&nbsp;&nbsp;&nbsp;condition &nbsp;&nbsp;&nbsp;&nbsp;= contains(&#91;"dev", "prod"&#93;, var.env)<br>&nbsp;&nbsp;&nbsp;&nbsp;error&#95;message = "env must be dev or prod."<br>&nbsp;&nbsp;}<br>}</code> |   |
| Types | `type = map(string)`<br><sub>also string, number, bool, list(string), set(string)</sub> | `type = object({ name = string, size = optional(number, 1) })`<br><sub>optional() attribute with a default</sub> |
| Values from a file | `terraform.tfvars`<br><sub>and *.auto.tfvars load automatically</sub> | `terraform plan -var-file=prod.tfvars`<br><sub>any other file</sub> |
| Local values | <code>locals {<br>&nbsp;&nbsp;name = "${var.env}-web"<br>}</code> | `local.name`<br><sub>declared in locals, used as local.</sub> |
| Output a value | <code>output "public&#95;ip" {<br>&nbsp;&nbsp;value &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= aws&#95;instance.web.public&#95;ip<br>&nbsp;&nbsp;description = "Web server IP"<br>}</code> | `sensitive = true`<br><sub>hide a secret output in the CLI</sub> |
| Read another configuration's outputs | <code>data "terraform&#95;remote&#95;state" "network" {<br>&nbsp;&nbsp;backend = "s3"<br>&nbsp;&nbsp;config = {<br>&nbsp;&nbsp;&nbsp;&nbsp;bucket = "acme-tfstate"<br>&nbsp;&nbsp;&nbsp;&nbsp;key &nbsp;&nbsp;&nbsp;= "network/terraform.tfstate"<br>&nbsp;&nbsp;&nbsp;&nbsp;region = "us-east-1"<br>&nbsp;&nbsp;}<br>}</code> | `data.terraform_remote_state.network.outputs.vpc_id` |

### 12. Resources, data sources and meta-arguments

**Resources and data sources**

| Action | In your .tf files | More options |
| --- | --- | --- |
| Create a resource | <code>resource "aws&#95;s3&#95;bucket" "logs" {<br>&nbsp;&nbsp;bucket = "acme-logs"<br>}</code> | `aws_s3_bucket.logs.arn`<br><sub>refer to it as type.name.attribute</sub> |
| Read something that already exists | `data "aws_caller_identity" "current" {}`<br><sub>data sources only read; they never change anything</sub> | `data.aws_caller_identity.current.account_id` |

**Several copies**

| Action | In your .tf files | More options |
| --- | --- | --- |
| A fixed number of copies | <code>resource "aws&#95;instance" "web" {<br>&nbsp;&nbsp;count = 3<br>&nbsp;&nbsp;&#35; ...<br>}</code> | `aws_instance.web[0]`<br><sub>count.index is 0, 1 and 2 inside the block</sub> |
| One copy per item in a map or set | `for_each = toset(["a", "b"])`<br><sub>each.key and each.value inside the block</sub> | `aws_instance.web["a"]`<br><sub>how you refer to one copy</sub> |
| Create it only sometimes | `count = var.enabled ? 1 : 0`<br><sub>0 means don't create it</sub> |   |
| Repeat a nested block | <code>dynamic "ingress" {<br>&nbsp;&nbsp;for&#95;each = var.ports<br>&nbsp;&nbsp;content {<br>&nbsp;&nbsp;&nbsp;&nbsp;from&#95;port = ingress.value<br>&nbsp;&nbsp;&nbsp;&nbsp;to&#95;port &nbsp;&nbsp;= ingress.value<br>&nbsp;&nbsp;&nbsp;&nbsp;protocol &nbsp;= "tcp"<br>&nbsp;&nbsp;}<br>}</code> |   |

**Order and lifecycle**

| Action | In your .tf files | More options |
| --- | --- | --- |
| Depend on something Terraform can't see | `depends_on = [aws_iam_role_policy.read]`<br><sub>references already create dependencies; use this only when they don't</sub> |   |
| Replace without downtime | <code>lifecycle {<br>&nbsp;&nbsp;create&#95;before&#95;destroy = true<br>}</code> |   |
| Ignore changes made elsewhere | <code>lifecycle {<br>&nbsp;&nbsp;ignore&#95;changes = &#91;tags&#93;<br>}</code> |   |
| Prevent accidental deletion | <code>lifecycle {<br>&nbsp;&nbsp;prevent&#95;destroy = true<br>}</code> |   |
| Re-create when something else changes | <code>lifecycle {<br>&nbsp;&nbsp;replace&#95;triggered&#95;by = &#91;aws&#95;launch&#95;template.web.latest&#95;version&#93;<br>}</code> |   |
| Check a condition before changing anything | <code>lifecycle {<br>&nbsp;&nbsp;precondition {<br>&nbsp;&nbsp;&nbsp;&nbsp;condition &nbsp;&nbsp;&nbsp;&nbsp;= var.size &lt;= 10<br>&nbsp;&nbsp;&nbsp;&nbsp;error&#95;message = "size must be 10 or less."<br>&nbsp;&nbsp;}<br>}</code> |   |

### 13. Providers, versions and modules

> **Version constraints** — `= 1.2.0` exactly that version · `>= 1.2` that or newer · `~> 1.2` 1.2 or newer but below 2.0 · `~> 1.2.0` 1.2.x only. Use `~>` in your root configuration and commit .terraform.lock.hcl so everyone gets the same provider builds.

**Providers and versions**

| Action | Code or command | More options |
| --- | --- | --- |
| Pin Terraform and provider versions | <code>terraform {<br>&nbsp;&nbsp;required&#95;version = "&gt;= 1.10"<br>&nbsp;&nbsp;required&#95;providers {<br>&nbsp;&nbsp;&nbsp;&nbsp;aws = {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;source &nbsp;= "hashicorp/aws"<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;version = "&#126;&gt; 6.0"<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;}<br>}</code> | `terraform init -upgrade`<br><sub>run after changing a version</sub> |
| Configure a provider | <code>provider "aws" {<br>&nbsp;&nbsp;region = var.region<br>}</code> | <code>provider "azurerm" {<br>&nbsp;&nbsp;subscription&#95;id = var.subscription&#95;id<br>&nbsp;&nbsp;features {}<br>}</code> |
| A second copy of a provider | <code>provider "aws" {<br>&nbsp;&nbsp;alias &nbsp;= "west"<br>&nbsp;&nbsp;region = "us-west-2"<br>}</code> | `provider = aws.west`<br><sub>inside a resource that should use it</sub> |

**Modules**

| Action | Code or command | More options |
| --- | --- | --- |
| Use a local module | <code>module "network" {<br>&nbsp;&nbsp;source = "./modules/network"<br>&nbsp;&nbsp;cidr &nbsp;&nbsp;= "10.0.0.0/16"<br>}</code> | `module.network.vpc_id`<br><sub>use the module's outputs</sub> |
| Use a registry module | <code>module "vpc" {<br>&nbsp;&nbsp;source &nbsp;= "terraform-aws-modules/vpc/aws"<br>&nbsp;&nbsp;version = "&#126;&gt; 6.0"<br>}</code> | `registry.terraform.io`<br><sub>browse modules and their inputs</sub> |
| Use a module from Git | `source = "git::https://github.com/acme/modules.git//network?ref=v1.2.0"`<br><sub>pin to a tag with ?ref=</sub> |   |
| Pass a provider into a module | `providers = { aws = aws.west }`<br><sub>inside the module block</sub> |   |
| After adding or changing a module | `terraform init` | `terraform get -update` |

### 14. Expressions and functions

| Action | Example | More options |
| --- | --- | --- |
| Try any of these interactively | `terraform console`<br><sub>type exit or press Ctrl+D to leave</sub> | `echo 'upper("web")' \| terraform console`<br><sub>one answer, for scripts</sub> |
| Insert a value into text | `"${var.env}-web"` | `format("%s-%s", var.env, var.app)` |
| If / else | `var.env == "prod" ? 3 : 1` |   |
| Transform a list | `[for s in var.names : upper(s)]` | `[for s in var.names : s if s != ""]`<br><sub>filter with if</sub> |
| Build a map | `{ for k, v in var.tags : k => upper(v) }` |   |
| One attribute from every copy | `aws_instance.web[*].id`<br><sub>for count resources</sub> | `values(aws_instance.web)[*].id`<br><sub>for for_each resources</sub> |
| Maps | `merge(local.tags, { Name = "web" })` | `lookup(var.amis, var.region, "ami-default")`<br><sub>a value with a fallback</sub> |
| Strings | `join(", ", var.names)` | `split(",", var.csv)`<br>`replace(var.name, "_", "-")`<br>`lower(var.name)` |
| Lists | `length(var.names)` | `concat(var.a, var.b)`<br>`flatten(var.nested)`<br>`distinct(var.names)`<br>`contains(var.names, "web")` |
| Networking | `cidrsubnet("10.0.0.0/16", 8, 1)`<br><sub>gives 10.0.1.0/24</sub> | `cidrhost("10.0.1.0/24", 5)`<br><sub>gives 10.0.1.5</sub> |
| Files and templates | `file("${path.module}/init.sh")` | `templatefile("${path.module}/init.tftpl", { name = var.name })` |
| JSON and YAML | `jsonencode({ enabled = true })` | `jsondecode(file("config.json"))`<br>`yamldecode(file("config.yaml"))` |
| Handle missing values | `try(var.settings.size, 1)`<br><sub>falls back if the attribute is missing</sub> | `coalesce(var.name, "default")`<br>`can(regex("^ami-", var.ami_id))` |
| Multi-line text | <code>user&#95;data = &lt;&lt;-EOT<br>&nbsp;&nbsp;&#35;!/bin/bash<br>&nbsp;&nbsp;echo "hello"<br>&nbsp;&nbsp;EOT</code><br><sub>&lt;&lt;- removes the indentation</sub> |   |

### 15. Tests and checks

| Action | In your .tftest.hcl or .tf files | More options |
| --- | --- | --- |
| A test file | <code>&#35; tests/web.tftest.hcl<br>run "bucket&#95;name" {<br>&nbsp;&nbsp;command = plan<br>&nbsp;&nbsp;assert {<br>&nbsp;&nbsp;&nbsp;&nbsp;condition &nbsp;&nbsp;&nbsp;&nbsp;= aws&#95;s3&#95;bucket.logs.bucket == "acme-logs"<br>&nbsp;&nbsp;&nbsp;&nbsp;error&#95;message = "Unexpected bucket name."<br>&nbsp;&nbsp;}<br>}</code> | `terraform test`<br><sub>runs every test file</sub> |
| Test without a cloud account | `mock_provider "aws" {}`<br><sub>in a .tftest.hcl file: fake provider responses</sub> |   |
| Ongoing health check | <code>check "site&#95;up" {<br>&nbsp;&nbsp;data "http" "site" {<br>&nbsp;&nbsp;&nbsp;&nbsp;url = "https://example.com"<br>&nbsp;&nbsp;}<br>&nbsp;&nbsp;assert {<br>&nbsp;&nbsp;&nbsp;&nbsp;condition &nbsp;&nbsp;&nbsp;&nbsp;= data.http.site.status&#95;code == 200<br>&nbsp;&nbsp;&nbsp;&nbsp;error&#95;message = "Site is down."<br>&nbsp;&nbsp;}<br>}</code> | `warns only`<br><sub>a failed check never stops a plan or apply</sub> |

### 16. Best practices and documentation

> **Best practices**
> 1. **Keep state remote, locked and private.** Use a backend with locking (S3 with use_lockfile, Azure Storage or HCP Terraform), turn on versioning so you can recover an old copy, and limit who can read it. Never commit terraform.tfstate: it stores secrets in plain text.
> 2. **Review a saved plan, then apply that plan.** Run `terraform plan -out=tfplan`, read every destroy and replace, then run `terraform apply tfplan`. In a team, run the plan on every pull request.
> 3. **Pin versions.** Set required_version, give providers and registry modules `~>` constraints, and commit .terraform.lock.hcl so every person and pipeline uses the same provider builds.
> 4. **Keep secrets out of code and Git.** No passwords or keys in .tf files or committed .tfvars files. Use environment variables, a secrets manager, or ephemeral values and write-only arguments, and mark secret outputs sensitive.
> 5. **Use short-lived credentials.** Prefer SSO logins and OIDC in pipelines over long-lived access keys, and give each pipeline only the permissions it needs.
> 6. **Change state through code.** Use import, moved and removed blocks so every state change is planned and reviewed, and back up with `terraform state pull` before any state command.
> 7. **Separate environments.** Give dev and prod separate state and separate credentials, so a mistake in dev can't reach prod.
> 8. **Automate the checks.** Run `terraform fmt -check`, `terraform validate`, TFLint, a security scanner and `terraform test` in CI. Keep `-target` and `-auto-approve` for emergencies and automation.
> 9. **Write code others can read.** Follow the style guide's file layout (terraform.tf, providers.tf, variables.tf, main.tf, outputs.tf), give every variable a type and description, and use for_each when items have their own names: with count, removing an item from the middle changes or re-creates every copy after it.
> 10. **Protect what matters.** Add prevent_destroy to databases and state storage, and tag resources so you know who owns them.

> **Official documentation**
> - Getting started: [Install Terraform](https://developer.hashicorp.com/terraform/install), [CLI commands](https://developer.hashicorp.com/terraform/cli/commands), [style guide](https://developer.hashicorp.com/terraform/language/style)
> - Commands: [init](https://developer.hashicorp.com/terraform/cli/commands/init), [plan](https://developer.hashicorp.com/terraform/cli/commands/plan), [apply](https://developer.hashicorp.com/terraform/cli/commands/apply), [destroy](https://developer.hashicorp.com/terraform/cli/commands/destroy), [state](https://developer.hashicorp.com/terraform/cli/commands/state), [import](https://developer.hashicorp.com/terraform/cli/commands/import), [workspace](https://developer.hashicorp.com/terraform/cli/commands/workspace), [output](https://developer.hashicorp.com/terraform/cli/commands/output), [fmt](https://developer.hashicorp.com/terraform/cli/commands/fmt), [validate](https://developer.hashicorp.com/terraform/cli/commands/validate), [console](https://developer.hashicorp.com/terraform/cli/commands/console), [test](https://developer.hashicorp.com/terraform/cli/commands/test), [query](https://developer.hashicorp.com/terraform/cli/commands/query), [providers lock](https://developer.hashicorp.com/terraform/cli/commands/providers/lock), [force-unlock](https://developer.hashicorp.com/terraform/cli/commands/force-unlock)
> - Language: [variable block](https://developer.hashicorp.com/terraform/language/block/variable), [import block](https://developer.hashicorp.com/terraform/language/block/import), [moved block](https://developer.hashicorp.com/terraform/language/block/moved), [removed block](https://developer.hashicorp.com/terraform/language/block/removed), [terraform block](https://developer.hashicorp.com/terraform/language/block/terraform), [version constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints), [meta-arguments](https://developer.hashicorp.com/terraform/language/meta-arguments), [functions](https://developer.hashicorp.com/terraform/language/functions), [tests](https://developer.hashicorp.com/terraform/language/tests), [sensitive and ephemeral data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data), [dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock), [bulk import](https://developer.hashicorp.com/terraform/language/import/bulk)
> - State and backends: [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3), [AzureRM backend](https://developer.hashicorp.com/terraform/language/backend/azurerm), [state locking](https://developer.hashicorp.com/terraform/language/state/locking), [workspaces](https://developer.hashicorp.com/terraform/language/state/workspaces)
> - Troubleshooting: [environment variables](https://developer.hashicorp.com/terraform/cli/config/environment-variables), [debugging and logs](https://developer.hashicorp.com/terraform/internals/debugging)
> - Other: [Terraform Registry](https://registry.terraform.io/), [OpenTofu docs](https://opentofu.org/docs/)
