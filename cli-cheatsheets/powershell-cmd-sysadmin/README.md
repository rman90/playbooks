# PowerShell and CMD Sysadmin Cheat Sheet

Everyday Windows admin commands side by side in CMD and PowerShell.

| Version | Link |
| --- | --- |
| Styled web page | **[Open on GitHub Pages](https://rman90.github.io/playbooks/cli-cheatsheets/powershell-cmd-sysadmin/powershell-cmd-sysadmin-cheat-sheet.html)** |
| Read on GitHub (Markdown) | [powershell-cmd-sysadmin-cheat-sheet.md](powershell-cmd-sysadmin-cheat-sheet.md) |
| Source file | [powershell-cmd-sysadmin-cheat-sheet.html](powershell-cmd-sysadmin-cheat-sheet.html) |

## Sections

1. **Files and Text:** navigating, listing, viewing and searching files, zip and unzip, redirection, editing the command line (undo, redo, deleting words), and getting help and finding a command's parameters
2. **Sysadmin Workflows:** processes, CPU and memory, disks, partitions and volumes, services, users and sessions, and installing software (winget, .msi and .exe installers, PowerShell modules, Windows features), with best practices and links to the official documentation
3. **Network Troubleshooting:** connectivity, IP config, DNS, ports, Get-NetAdapter, nslookup, hostname from an IP or MAC

## Adding commands

The HTML file is plain, editable HTML. To add a command, copy an existing row (a `<div class="r">` line) in the right section and change the text:

- `chip k` boxes are CMD (orange) and `chip p` boxes are PowerShell (blue).
- `<span class="n">` adds a small note under a command.
- `chip na` shows a greyed-out "not built in".

Then update the Markdown copy so both versions match.
