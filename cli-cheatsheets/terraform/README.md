# Terraform Cheat Sheet

Everyday Terraform commands and configuration in the same format as the [PowerShell and CMD](../powershell-cmd-sysadmin/) and [Linux](../linux-sysadmin/) cheat sheets. Each row shows the common form of a command next to its most useful options and variations.

## Terraform project layout

A typical project, and what each file holds. Terraform reads every `.tf` file in the folder you run it from as one configuration, so the `.tf` file names are a convention, not a requirement.

```text
my-project/
├── terraform.tf              # Terraform and provider version requirements
├── backend.tf                # where state is stored (S3, Azure Storage, ...)
├── providers.tf              # provider settings, such as region
├── variables.tf              # input variables: type, description, default
├── locals.tf                 # named values reused across the project
├── main.tf                   # resources, data sources and module calls
├── outputs.tf                # values to show or share after apply
├── terraform.tfvars          # variable values, loaded automatically
├── prod.tfvars               # values for one environment, loaded with -var-file
├── .terraform.lock.hcl       # exact provider versions and checksums
├── .gitignore                # keeps state, plans and secrets out of Git
├── modules/
│   └── network/              # a reusable module, called from main.tf
│       ├── main.tf           # the module's resources
│       ├── variables.tf      # inputs the module accepts
│       └── outputs.tf        # values the module returns
├── tests/
│   └── main.tftest.hcl       # tests run by terraform test
│
│   # Created by Terraform: never edit or commit
├── .terraform/               # downloaded providers and modules
├── terraform.tfstate         # state, when no remote backend is set
└── terraform.tfstate.backup  # previous copy of the local state
```

| File | Commit to Git? |
| --- | --- |
| `*.tf`, `*.tftest.hcl`, `.gitignore` | Yes |
| `.terraform.lock.hcl` | Yes, so everyone gets the same provider builds |
| `*.tfvars` | Only if it holds no secrets |
| `.terraform/`, `*.tfstate`, `*.tfstate.*`, saved plans | No: state and plans can contain secrets in plain text |

Small projects often need only `terraform.tf`, `providers.tf`, `variables.tf`, `main.tf` and `outputs.tf`. Subfolders are not read automatically: a module is used only when a `module` block calls it.

## Open the cheat sheet

| Version | Link |
| --- | --- |
| Styled web page | **[Open on GitHub Pages](https://rman90.github.io/playbooks/cli-cheatsheets/terraform/terraform-cheat-sheet.html)** |
| Read on GitHub (Markdown) | [terraform-cheat-sheet.md](terraform-cheat-sheet.md) |
| Source file | [terraform-cheat-sheet.html](terraform-cheat-sheet.html) |

## Sections

1. Core Workflow: installing, `init`, `fmt`, `validate` and `test`, `plan` and `apply`, `destroy`, plus the files to commit and to keep out of Git
2. State, Environments and Troubleshooting: state commands, `import`, `moved` and `removed` blocks, workspaces and backends (S3, Azure Storage, HCP Terraform), environment variables with Bash and PowerShell side by side, and common errors with their fixes
3. Writing Configuration: variables, locals and outputs, resources and meta-arguments (`count`, `for_each`, `lifecycle`), providers, versions and modules, expressions and functions, tests and checks, best practices, and links to the official documentation

Commands and syntax were checked against the Terraform v1.17 documentation. Examples use AWS resource names; the same commands work with any provider.
