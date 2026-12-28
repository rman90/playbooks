# Terraform Cheat Sheet

Everyday Terraform commands and configuration in the same format as the [PowerShell and CMD](../powershell-cmd-sysadmin/) and [Linux](../linux-sysadmin/) cheat sheets. Each row shows the common form of a command next to its most useful options and variations.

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
