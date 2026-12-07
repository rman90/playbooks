# PowerShell and CMD Sysadmin Cheat Sheet

Everyday Windows admin commands side by side in **CMD** and **PowerShell**. **[View the styled version](https://rman90.github.io/playbooks/cli-cheatsheets/powershell-cmd-sysadmin/powershell-cmd-sysadmin-cheat-sheet.html)** on GitHub Pages.

## Contents

- [Part 1: Files and text](#part-1-files-and-text)
  - [1. Navigating directories and drives](#1-navigating-directories-and-drives)
  - [2. Listing files and folders](#2-listing-files-and-folders)
  - [3. Viewing file contents](#3-viewing-file-contents)
  - [4. Searching and parsing text](#4-searching-and-parsing-text)
  - [5. Opening files in a text editor](#5-opening-files-in-a-text-editor)
  - [6. Zip and unzip files](#6-zip-and-unzip-files)
  - [7. Redirection, piping and shortcuts](#7-redirection-piping-and-shortcuts)
  - [8. Editing the command line: undo, redo and deleting words](#8-editing-the-command-line-undo-redo-and-deleting-words)
  - [9. Getting help and finding a command's parameters](#9-getting-help-and-finding-a-commands-parameters)
- [Part 2: Sysadmin workflows](#part-2-sysadmin-workflows)
  - [10. Processes (Task Manager) and uptime](#10-processes-task-manager-and-uptime)
  - [11. CPU, memory and RAM](#11-cpu-memory-and-ram)
  - [12. Disks, partitions and volumes](#12-disks-partitions-and-volumes)
  - [13. Services (start, stop, restart)](#13-services-start-stop-restart)
  - [14. Users and sessions](#14-users-and-sessions)
  - [15. Installing, updating and removing software](#15-installing-updating-and-removing-software)
- [Part 3: Network troubleshooting](#part-3-network-troubleshooting)
  - [16. Network troubleshooting](#16-network-troubleshooting)
  - [17. Get-NetAdapter and related sub-commands](#17-get-netadapter-and-related-sub-commands)
  - [18. nslookup sub-commands](#18-nslookup-sub-commands)
  - [19. Hostname from an IP or MAC address](#19-hostname-from-an-ip-or-mac-address)

---

## Part 1: Files and text

*Moving through folders, listing, viewing and searching files, zipping, editing the command line, and getting help*

### 1. Navigating directories and drives

| Action | CMD | PowerShell |
| --- | --- | --- |
| Show current directory | `cd` | `Get-Location`<br><sub>alias: gl, pwd</sub> |
| Change directory | `cd path\to\folder` | `Set-Location path\to\folder`<br><sub>alias: cd, sl</sub> |
| Go up one level | `cd ..` | `cd ..` |
| Go to root of current drive | `cd \` | `cd \` |
| Switch drives and go there | `cd /d D:\Projects`<br><sub>/d also changes the drive</sub> | `cd D:\Projects`<br><sub>drive switch is automatic</sub> |
| Go to your home folder | `cd %USERPROFILE%` | `cd ~` |
| Bookmark a folder, then return | `pushd path`<br><sub>later: popd</sub> | `Push-Location path`<br><sub>later: Pop-Location</sub> |

### 2. Listing files and folders

| Action | CMD | PowerShell |
| --- | --- | --- |
| List current folder | `dir` | `Get-ChildItem`<br><sub>alias: gci, ls, dir</sub> |
| List every subfolder too | `dir /s` | `Get-ChildItem -Recurse` |
| Names only, no details | `dir /b` | `(Get-ChildItem).Name` |
| Filter by pattern or extension | `dir *.log` | `Get-ChildItem *.log` |
| Include hidden files | `dir /a:h` | `Get-ChildItem -Force` |
| Sort by last modified | `dir /o:-d` | `Get-ChildItem \| Sort-Object LastWriteTime -Descending` |

### 3. Viewing file contents

| Action | CMD | PowerShell |
| --- | --- | --- |
| Print the whole file | `type file.txt` | `Get-Content file.txt`<br><sub>alias: gc, cat</sub> |
| Page through one screen at a time | `more file.txt` | `Get-Content file.txt \| more` |
| Show just the last N lines | `powershell -c "Get-Content file.txt -Tail 20"` | `Get-Content file.txt -Tail 20` |
| Live-follow a growing log file | *not built in* | `Get-Content file.txt -Tail 20 -Wait`<br><sub>like tail -f</sub> |
| Count the lines in a file | `find /c /v "" file.txt` | `(Get-Content file.txt).Count` |

### 4. Searching and parsing text

| Action | CMD | PowerShell |
| --- | --- | --- |
| Find a string in a file | `findstr "text" file.txt` | `Select-String "text" file.txt`<br><sub>alias: sls</sub> |
| Case-insensitive search | `findstr /i "text" file.txt` | `Select-String "text" file.txt`<br><sub>insensitive by default</sub> |
| Case-sensitive search | `findstr "text" file.txt`<br><sub>default behavior</sub> | `Select-String -CaseSensitive "text" file.txt` |
| Search many files, recursively | `findstr /s /i /n "text" *.log` | `Get-ChildItem -Recurse -Filter *.log \| Select-String "text"` |
| Search using a regex pattern | `findstr /r "^ERROR" file.txt` | `Select-String "^ERROR" file.txt`<br><sub>regex by default</sub> |
| Show line numbers with matches | `findstr /n "text" file.txt` | `Select-String "text" file.txt`<br><sub>line number shown automatically</sub> |
| Search for an exact literal phrase | `findstr /c:"exact phrase" file.txt` | `Select-String -SimpleMatch "exact phrase" file.txt` |

### 5. Opening files in a text editor

| Action | CMD | PowerShell |
| --- | --- | --- |
| Open in Notepad | `notepad file.txt` | `notepad file.txt` |
| Open in VS Code | `code file.txt` | `code file.txt` |
| Open current folder in File Explorer | `explorer .` | `explorer .` |
| Create a new file and open it | `notepad newfile.txt`<br><sub>prompts to create it</sub> | `New-Item newfile.txt; notepad newfile.txt` |

### 6. Zip and unzip files

> **tar is built into Windows 10 and 11** — it works the same in CMD and PowerShell and handles .zip, .tar.gz and .7z. `Expand-Archive` and `Compress-Archive` are PowerShell-only and handle .zip files only.

| Action | CMD | PowerShell |
| --- | --- | --- |
| Unzip into a folder | `tar -xf archive.zip -C C:\dest`<br><sub>the folder must already exist (mkdir C:\dest)</sub> | `Expand-Archive archive.zip -DestinationPath C:\dest`<br><sub>creates the folder if needed</sub> |
| Unzip into the current folder | `tar -xf archive.zip` | `Expand-Archive archive.zip -DestinationPath .` |
| Overwrite files that already exist | `tar -xf archive.zip`<br><sub>overwrites by default</sub> | `Expand-Archive archive.zip -DestinationPath C:\dest -Force`<br><sub>without -Force it stops at the first file that exists</sub> |
| List what is inside without extracting | `tar -tf archive.zip` | `tar -tf archive.zip`<br><sub>no Archive cmdlet for this; tar works in PowerShell too</sub> |
| Extract just one file | `tar -xf archive.zip folder/file.txt`<br><sub>use the path exactly as tar -tf shows it</sub> | `tar -xf archive.zip folder/file.txt` |
| Zip a folder | `tar -a -c -f backup.zip folder`<br><sub>-a picks the format from the file extension</sub> | `Compress-Archive -Path folder -DestinationPath backup.zip` |
| Zip only what is inside a folder | `tar -a -c -f backup.zip -C folder *` | `Compress-Archive -Path folder\* -DestinationPath backup.zip` |
| Add files to an existing zip | *not built in* | `Compress-Archive -Path new.txt -DestinationPath backup.zip -Update` |
| Extract a .tar.gz file | `tar -xzf file.tar.gz` | `tar -xzf file.tar.gz`<br><sub>Archive cmdlets only handle .zip</sub> |
| Extract a .7z file | `tar -xf file.7z`<br><sub>recent Windows 11; on older Windows install 7-Zip and run 7z x file.7z</sub> | `tar -xf file.7z` |

### 7. Redirection, piping and shortcuts

| Action | CMD | PowerShell |
| --- | --- | --- |
| Send output to a file (overwrite) | `command > out.txt` | `command > out.txt` |
| Append output to a file | `command >> out.txt` | `command >> out.txt` |
| Pipe output into another command | `dir \| findstr .txt` | `Get-ChildItem \| Where-Object Name -like "*.txt"` |
| Copy output to the clipboard | `dir \| clip` | `Get-ChildItem \| Set-Clipboard` |
| Browse command history | `doskey /history`<br><sub>or the up and down arrow keys</sub> | `Get-History`<br><sub>or the up and down arrow keys</sub> |
| Auto-complete a path | `Tab` | `Tab`<br><sub>press again to cycle matches</sub> |

### 8. Editing the command line: undo, redo and deleting words

> **Undo and redo only exist in PowerShell** — its prompt keeps an undo history for the line you are typing, so `Ctrl+Z` brings back a word you deleted and `Ctrl+Y` redoes it. CMD has no undo: retype the text, or press `Esc` and recall the whole command with the Up arrow. Undo only covers the line you are still typing; after you press Enter, use the Up arrow to get the command back.

| Action | CMD | PowerShell |
| --- | --- | --- |
| Undo the last edit (bring back deleted text) | *not built in* | `Ctrl+Z`<br><sub>press again to keep undoing</sub> |
| Redo something you undid | *not built in* | `Ctrl+Y` |
| Undo every change to the line | `Esc`<br><sub>clears the whole line</sub> | `Esc`<br><sub>clears a new line; a line recalled from history goes back to how it was</sub> |
| Delete the previous word | *not reliable in CMD* | `Ctrl+Backspace`<br><sub>also Ctrl+W</sub> |
| Delete the next word | `F4`<br><sub>then press Space: deletes up to the next space</sub> | `Ctrl+Delete`<br><sub>also Alt+D</sub> |
| Delete everything before the cursor | `Ctrl+Home` | `Ctrl+Home` |
| Delete everything after the cursor | `Ctrl+End` | `Ctrl+End` |
| Move one word left or right | `Ctrl+Left`<br>`Ctrl+Right` | `Ctrl+Left`<br>`Ctrl+Right` |
| Jump to the start or end of the line | `Home`<br>`End` | `Home`<br>`End` |
| Select a word, then cut or copy it | *select with the mouse* | `Shift+Ctrl+Left`<br><sub>then Ctrl+X to cut or Ctrl+C to copy</sub> |
| Select the whole line | *not built in* | `Ctrl+A` |
| List every editing shortcut | `doskey /?`<br><sub>history and F-key shortcuts</sub> | `Get-PSReadLineKeyHandler` |

### 9. Getting help and finding a command's parameters

> **Reading PowerShell syntax** — `Get-Command Get-ChildItem -Syntax` prints every parameter. [Square brackets] mean optional, a parameter without brackets is required, and &lt;angle brackets> show the kind of value it takes, such as &lt;string> or &lt;int>. `[[-Path] <string[]>]` means the whole parameter is optional and you can skip typing -Path. Some cmdlets print several lines, one per parameter set: use parameters from one line, don't mix lines. CMD uses /switches instead; add `/?` to any command to list them. `Get-Help` works offline but shows only the syntax until you run `Update-Help` once in an administrator window.

**See a command's parameters**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Show a command's help | `dir /?`<br><sub>works on almost every command</sub> | `Get-Help Get-ChildItem`<br><sub>alias: help (pages the output), man</sub> |
| List every parameter | `robocopy /? \| more`<br><sub>page through long help</sub> | `Get-Command Get-ChildItem -Syntax`<br><sub>one line per parameter set</sub> |
| Just the parameter names | *not built in* | `(Get-Command Get-ChildItem).Parameters.Keys`<br><sub>includes common ones like -Verbose</sub> |
| Details for every parameter | *not built in* | `Get-Help Get-ChildItem -Parameter *`<br><sub>required?, position, pipeline input</sub> |
| Details for one parameter | *not built in* | `Get-Help Get-ChildItem -Parameter Recurse` |
| Usage examples | *not built in* | `Get-Help Get-ChildItem -Examples`<br><sub>needs Update-Help first</sub> |
| Full documentation in the browser | *not built in* | `Get-Help Get-ChildItem -Online`<br><sub>works for most built-in cmdlets</sub> |
| Help for an .exe tool | `tar --help`<br><sub>most tools take /?, -? or --help</sub> | `ipconfig /?`<br><sub>the same switches work in PowerShell</sub> |
| Help inside diskpart, netsh or nslookup | `help`<br>`help list`<br><sub>at the DISKPART> prompt; netsh and nslookup also accept ?</sub> | `help`<br><sub>same tools, same prompts</sub> |

**Discover parameters as you type**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Menu of every parameter | *Tab completes file names only* | `Get-ChildItem -`<br>`Ctrl+Space`<br><sub>type the dash, then Ctrl+Space; Tab cycles through them one at a time</sub> |
| Allowed values for a parameter | *not built in* | `Set-ExecutionPolicy -ExecutionPolicy`<br><sub>then Ctrl+Space lists the allowed values</sub> |
| Fill in parameters in a form | *not built in* | `Show-Command Get-ChildItem`<br><sub>opens a window with a box for every parameter</sub> |

**Find the right command or property**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Find a command by keyword | `help \| findstr /i "copy"`<br><sub>built-in commands only</sub> | `Get-Command *volume*`<br><sub>or Get-Command -Noun Volume</sub> |
| Commands that have a certain parameter | *not built in* | `Get-Command -ParameterName DriveLetter` |
| Properties you can Select or filter on | *not built in* | `Get-Volume \| Get-Member -MemberType Property`<br><sub>what the output contains, for Select-Object and Where-Object</sub> |
| What an alias really runs | *not built in* | `Get-Alias gci`<br><sub>reverse: Get-Alias -Definition Get-ChildItem</sub> |
| Where a command lives | `where tar` | `Get-Command tar`<br><sub>the Source column shows the full path</sub> |
| Download the full help files | *not built in* | `Update-Help`<br><sub>run once as administrator; errors from a few modules are normal</sub> |

> **Official documentation** (Microsoft Learn)
> - CMD: [Windows commands A–Z reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
> - PowerShell: [cmdlet reference for 5.1](https://learn.microsoft.com/en-us/powershell/module/?view=powershell-5.1), [Get-Help](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help?view=powershell-5.1), [reading syntax diagrams (about_Command_Syntax)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_command_syntax?view=powershell-5.1)
> - Command-line editing: [PSReadLine key bindings (about_PSReadLine)](https://learn.microsoft.com/en-us/powershell/module/psreadline/about/about_psreadline?view=powershell-5.1)

> **Wildcards (both shells)**
>
> `*` matches any run of characters · `?` matches exactly one character

> **Handy PowerShell aliases**
>
> gci / ls / dir → Get-ChildItem  
> gc / cat / type → Get-Content  
> sls → Select-String  
> cd / sl → Set-Location  
> pwd / gl → Get-Location  
> rm / del → Remove-Item

---

## Part 2: Sysadmin workflows

*Processes, CPU and memory, disks and volumes, services (start, stop, restart), users and sessions, and installing software. Run as administrator for anything that changes state.*

### 10. Processes (Task Manager) and uptime

> **Get-Process vs. Get-ChildItem** — easy to mix up by name alone. `Get-Process` looks at what is running in memory right now, the same list as Task Manager's Processes tab. Use it to check CPU and RAM usage or to stop a hung program. `Get-ChildItem` looks at items stored in a location: files and folders by default (like `dir`), and registry keys or certificates if you point it at a different drive. Rule of thumb: if you would find it in Task Manager, use Get-Process; if you would find it by browsing folders, use Get-ChildItem.

| Action | CMD | PowerShell |
| --- | --- | --- |
| List all running processes | `tasklist` | `Get-Process`<br><sub>alias: gps</sub> |
| Find a specific process | `tasklist \| findstr chrome` | `Get-Process chrome` |
| Filter tasklist by exact criteria | `tasklist /FI "IMAGENAME eq chrome.exe"`<br><sub>/FI filters; stack several /FI for AND</sub> | `Get-Process \| Where-Object Name -eq "chrome"` |
| Filter by memory usage (KB) | `tasklist /FI "MEMUSAGE gt 100000"` | `Get-Process \| Where-Object WS -gt 100MB` |
| Show only the first 20 results | *no native "first N"; use /FI filters instead* | `Get-Process \| Select-Object -First 20` |
| See CPU and memory per process | `tasklist /v` | `Get-Process \| Sort-Object CPU -Descending` |
| End a process by name | `taskkill /IM chrome.exe /F` | `Stop-Process -Name chrome -Force` |
| End a process by PID | `taskkill /PID 1234 /F` | `Stop-Process -Id 1234 -Force` |
| Open Task Manager (GUI) | `taskmgr` | `taskmgr` |
| Show last boot time | `systeminfo \| find "System Boot Time"` | `(Get-CimInstance Win32_OperatingSystem).LastBootUpTime` |
| Show uptime (how long it has been running) | `net statistics workstation \| find "since"` | `(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime` |

### 11. CPU, memory and RAM

| Action | CMD | PowerShell |
| --- | --- | --- |
| Overall CPU usage (%) | `wmic cpu get loadpercentage` | `Get-CimInstance Win32_Processor \| Select LoadPercentage` |
| Total physical memory (RAM) | `systeminfo \| findstr /C:"Total Physical Memory"` | `Get-CimInstance Win32_ComputerSystem \| Select @{n='RAM_GB';e={[math]::Round($_.TotalPhysicalMemory/1GB,1)} }` |
| Free or available memory | `systeminfo \| findstr /C:"Available Physical Memory"` | `Get-CimInstance Win32_OperatingSystem \| Select @{n='FreeGB';e={[math]::Round($_.FreePhysicalMemory/1MB,1)} }` |
| Memory used (GB, used vs. total) | *subtract Available from Total above* | `Get-CimInstance Win32_OperatingSystem \| % {"{0:N1} / {1:N1} GB" -f (($_.TotalVisibleMemorySize-$_.FreePhysicalMemory)/1MB),($_.TotalVisibleMemorySize/1MB)}` |
| Memory used (%) | `typeperf "\Memory\% Committed Bytes In Use" -sc 1` | `(Get-Counter '\Memory\% Committed Bytes In Use').CounterSamples.CookedValue` |
| Top processes by memory use | *no native sort* | `Get-Process \| Sort-Object WS -Descending \| Select -First 10` |
| Live resource graphs (GUI) | `resmon` | `resmon` |
| Detailed performance counters (GUI) | `perfmon` | `perfmon` |

### 12. Disks, partitions and volumes

> **Disk → partition → volume** — a **disk** is the physical drive (`Get-Disk`). A **partition** is a slice of that disk (`Get-Partition`). A **volume** is the formatted file system on a partition, usually with a drive letter, which is what File Explorer shows (`Get-Volume`). The Get- cmdlets work in a normal window. `diskpart` is interactive and needs an administrator window: run it, type the commands at the DISKPART> prompt, then type `exit`.

**Look at disks, partitions and volumes**

| Action | CMD | PowerShell |
| --- | --- | --- |
| List disks | `diskpart`<br>`list disk`<br><sub>list disk is typed at the DISKPART> prompt</sub> | `Get-Disk`<br><sub>size, GPT or MBR, and online status</sub> |
| Disk health, and SSD or HDD | *not built in* | `Get-PhysicalDisk \| Select FriendlyName, MediaType, HealthStatus` |
| List partitions | `select disk 0`<br>`list partition`<br><sub>at the DISKPART> prompt</sub> | `Get-Partition`<br>`Get-Partition -DiskNumber 0`<br><sub>every disk, or just disk 0</sub> |
| List volumes and drive letters | `list volume`<br><sub>at the DISKPART> prompt</sub> | `Get-Volume`<br><sub>file system, health, size and free space</sub> |
| Which partition is drive C: | `select volume C`<br>`detail volume`<br><sub>also shows which disk it is on</sub> | `Get-Partition -DriveLetter C` |
| Trace a drive letter back to its disk | *not built in* | `Get-Volume -DriveLetter C \| Get-Partition \| Get-Disk` |
| Open Disk Management (GUI) | `diskmgmt.msc` | `diskmgmt.msc` |

**Free space**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Free space on one drive | `dir C:\ \| find "bytes free"` | `Get-Volume -DriveLetter C`<br><sub>see the SizeRemaining column</sub> |
| Free and total space in GB | *not built in* | `Get-Volume -DriveLetter C \| Select DriveLetter, @{n='FreeGB';e={[math]::Round($_.SizeRemaining/1GB,1)} }, @{n='SizeGB';e={[math]::Round($_.Size/1GB,1)} }` |
| Free space on every drive | *run dir on each drive* | `Get-PSDrive -PSProvider FileSystem`<br><sub>Used and Free are in bytes</sub> |

**Check and change (run as administrator)**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Scan a drive for errors | `chkdsk C:`<br><sub>read-only scan</sub> | `Repair-Volume -DriveLetter C -Scan` |
| Fix file system errors | `chkdsk C: /f`<br><sub>C: is fixed at the next reboot</sub> | `Repair-Volume -DriveLetter C -SpotFix` |
| Extend C: into free space | `select volume C`<br>`extend`<br><sub>free space must sit right after the partition</sub> | `Resize-Partition -DriveLetter C -Size (Get-PartitionSupportedSize -DriveLetter C).SizeMax` |
| Change a drive letter | `select volume 3`<br>`assign letter=E` | `Set-Partition -DriveLetter D -NewDriveLetter E` |
| Rename a volume | `label D: Backup` | `Set-Volume -DriveLetter D -NewFileSystemLabel "Backup"` |
| Set up a brand-new blank disk | `select disk 1`<br>`convert gpt`<br>`create partition primary`<br>`format fs=ntfs quick label=Data`<br>`assign`<br><sub>check the disk number first; this erases the disk</sub> | `Initialize-Disk -Number 1 -PartitionStyle GPT`<br>`New-Partition -DiskNumber 1 -UseMaximumSize -AssignDriveLetter \| Format-Volume -FileSystem NTFS -NewFileSystemLabel Data`<br><sub>check the disk number first with Get-Disk</sub> |
| Optimize a drive (TRIM or defrag) | `defrag C: /O` | `Optimize-Volume -DriveLetter C`<br><sub>TRIM on SSDs, defrag on hard drives</sub> |

### 13. Services (start, stop, restart)

| Action | CMD | PowerShell |
| --- | --- | --- |
| List all services | `sc query`<br><sub>or: net start (running only)</sub> | `Get-Service`<br><sub>alias: gsv</sub> |
| Check one service's status | `sc query spooler` | `Get-Service spooler` |
| Start a service | `net start spooler` | `Start-Service spooler` |
| Stop a service | `net stop spooler` | `Stop-Service spooler` |
| Restart a service | `net stop spooler && net start spooler` | `Restart-Service spooler` |
| Change startup type | `sc config spooler start= auto`<br><sub>the space after start= is required</sub> | `Set-Service spooler -StartupType Automatic` |
| Open Services console (GUI) | `services.msc` | `services.msc` |

### 14. Users and sessions

| Action | CMD | PowerShell |
| --- | --- | --- |
| List local user accounts | `net user` | `Get-LocalUser` |
| See details on one user | `net user ross` | `Get-LocalUser ross \| Format-List *` |
| List logged-in sessions | `query user`<br><sub>or: quser</sub> | `query user`<br><sub>same command works in PowerShell</sub> |
| Log off a session by ID | `logoff 2` | `logoff 2` |
| Show current user | `whoami` | `whoami` |
| Show current user's group membership | `whoami /groups` | `whoami /groups` |
| List local Administrators group | `net localgroup administrators` | `Get-LocalGroupMember Administrators` |
| Add a user to a local group | `net localgroup administrators ross /add` | `Add-LocalGroupMember -Group Administrators -Member ross` |

### 15. Installing, updating and removing software

> **Best practices for installing software**
> 1. **Use winget first.** It downloads from the link in a reviewed manifest, checks the file's SHA256 hash before running it, and can update and remove the app later the same way. It works the same in CMD and PowerShell.
> 2. **Check before you install, and install by ID.** `winget show --id 7zip.7zip -e` shows the publisher, download link and hash: make sure they belong to the real vendor. Search results can include lookalike names, so install with `--id` and `-e` (exact match).
> 3. **Downloading it yourself?** Use the vendor's own website, never a mirror site or an ad. Before you run the file, compare its hash with the one the vendor publishes and check that the digital signature names the vendor.
> 4. **Use the least privilege.** Per-user installs (`--scope user`, `-Scope CurrentUser`) don't need admin. Run as administrator only when the installer needs it.
> 5. **Script installs silently, keep a log and check the exit code.** 0 = success, 3010 = success but a restart is needed, 1603 = failed (read the log), 1618 = another install is already running.
> 6. **Test first.** Try unfamiliar software in Windows Sandbox or a VM before it goes on a real PC, and make sure a server is backed up before you install on it.
> 7. **Keep software updated and remove what you don't use.** Run `winget upgrade` regularly: out-of-date apps are a common way attackers get in.
> 8. **Follow company policy.** On a managed work PC, IT may deploy software for you (for example through Intune or Company Portal). Use that, and never turn off antivirus or other security tools to make an install work.
> 9. **Read scripts before you run them.** Don't paste one-liners like `irm https://example.com/install.ps1 | iex` from a website: save the script, read it, then run it.

**Find and check an app first (winget)**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Search for an app | `winget search 7zip`<br><sub>the first run asks you to accept the source terms: type Y</sub> | `winget search 7zip`<br><sub>the first run asks you to accept the source terms: type Y</sub> |
| Check the publisher, download link and hash | `winget show --id 7zip.7zip -e`<br><sub>Publisher and Installer Url should belong to the real vendor</sub> | `winget show --id 7zip.7zip -e`<br><sub>Publisher and Installer Url should belong to the real vendor</sub> |
| List installed software | `winget list`<br><sub>add a name to filter: winget list 7zip</sub> | `Get-Package -ProviderName Programs`<br><sub>Windows PowerShell 5.1 only; winget list works too</sub> |
| Where winget downloads from | `winget source list`<br><sub>winget = community repository, msstore = Microsoft Store</sub> | `winget source list`<br><sub>winget = community repository, msstore = Microsoft Store</sub> |

**Install, update and remove (winget)**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Install an app | `winget install --id 7zip.7zip -e`<br><sub>-e (exact) stops a lookalike name being picked</sub> | `winget install --id 7zip.7zip -e`<br><sub>-e (exact) stops a lookalike name being picked</sub> |
| Install for your account only (no admin) | `winget install --id Microsoft.VisualStudioCode -e --scope user`<br><sub>only for apps that offer a per-user installer</sub> | `winget install --id Microsoft.VisualStudioCode -e --scope user`<br><sub>only for apps that offer a per-user installer</sub> |
| Install a specific version | `winget install --id 7zip.7zip -e --version 26.05`<br><sub>list versions: winget show --id 7zip.7zip --versions</sub> | `winget install --id 7zip.7zip -e --version 26.05`<br><sub>list versions: winget show --id 7zip.7zip --versions</sub> |
| Unattended install for scripts | `winget install --id 7zip.7zip -e --silent --accept-package-agreements --accept-source-agreements`<br><sub>the accept flags agree to the licence for you, so read it first</sub> | `winget install --id 7zip.7zip -e --silent --accept-package-agreements --accept-source-agreements`<br><sub>the accept flags agree to the licence for you, so read it first</sub> |
| See which apps have updates | `winget upgrade` | `winget upgrade` |
| Update one app, or everything | `winget upgrade --id 7zip.7zip -e`<br>`winget upgrade --all`<br><sub>check the list from winget upgrade before using --all</sub> | `winget upgrade --id 7zip.7zip -e`<br>`winget upgrade --all`<br><sub>check the list from winget upgrade before using --all</sub> |
| Stop an app being updated | `winget pin add --id 7zip.7zip`<br><sub>undo with winget pin remove --id 7zip.7zip</sub> | `winget pin add --id 7zip.7zip`<br><sub>undo with winget pin remove --id 7zip.7zip</sub> |
| Uninstall an app | `winget uninstall --id 7zip.7zip -e`<br><sub>works for most apps, even ones not installed with winget</sub> | `winget uninstall --id 7zip.7zip -e`<br><sub>works for most apps, even ones not installed with winget</sub> |
| Move your apps to a new PC | `winget export -o apps.json`<br>`winget import -i apps.json`<br><sub>export on the old PC, import on the new one</sub> | `winget export -o apps.json`<br>`winget import -i apps.json`<br><sub>export on the old PC, import on the new one</sub> |

**Installers you downloaded (.msi and .exe)**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Check the file's hash | `certutil -hashfile setup.msi SHA256`<br><sub>compare with the hash on the vendor's download page</sub> | `Get-FileHash setup.msi`<br><sub>SHA256 by default</sub> |
| Check the digital signature | *right-click > Properties > Digital Signatures* | `Get-AuthenticodeSignature setup.msi`<br><sub>Status should be Valid and SignerCertificate should name the vendor</sub> |
| Remove the downloaded-from-the-internet mark | *right-click > Properties > Unblock* | `Unblock-File setup.msi`<br><sub>only after the hash and signature check out</sub> |
| Install an .msi silently with a log | `start /wait msiexec /i setup.msi /qn /norestart /l*v install.log`<br><sub>/qn hides the installer; start /wait waits for it to finish</sub> | `$p = Start-Process msiexec.exe -ArgumentList '/i setup.msi /qn /norestart /l*v install.log' -Wait -PassThru`<br><sub>-Wait waits for it to finish</sub> |
| Check whether it worked | `echo %errorlevel%`<br><sub>0 = OK, 3010 = OK but restart needed, 1603 = failed</sub> | `$p.ExitCode`<br><sub>same codes; read install.log if it failed</sub> |
| Uninstall an .msi silently | `msiexec /x setup.msi /qn /norestart`<br><sub>or put the product code in place of the file: msiexec /x {GUID}</sub> | `msiexec /x setup.msi /qn /norestart`<br><sub>or put the product code in place of the file: msiexec /x {GUID}</sub> |
| Silent install for an .exe installer | `setup.exe /?`<br><sub>switches vary (/S, /silent, /quiet): check the vendor's docs</sub> | `Start-Process .\setup.exe -ArgumentList '/S' -Wait`<br><sub>use the switch the vendor documents</sub> |
| Run an installer as administrator | *open CMD with Run as administrator first* | `Start-Process .\setup.exe -Verb RunAs`<br><sub>shows the UAC prompt</sub> |

**PowerShell modules**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Find a module and check who publishes it | *not built in* | `Find-Module ExchangeOnlineManagement \| Select Name, Version, Author`<br><sub>searches the PowerShell Gallery</sub> |
| Download it to read the code first | *not built in* | `Save-Module ExchangeOnlineManagement -Path C:\Temp\review`<br><sub>nothing is installed; the folder must exist</sub> |
| Install for your account only | *not built in* | `Install-Module ExchangeOnlineManagement -Scope CurrentUser`<br><sub>no admin needed; say Y to the untrusted-repository prompt only for modules you have checked</sub> |
| List installed modules | *not built in* | `Get-InstalledModule`<br><sub>only modules installed with Install-Module</sub> |
| Update a module | *not built in* | `Update-Module ExchangeOnlineManagement` |
| Remove a module | *not built in* | `Uninstall-Module ExchangeOnlineManagement` |

**Windows features and RSAT (run as administrator)**

| Action | CMD | PowerShell |
| --- | --- | --- |
| List optional features | `dism /online /get-features /format:table` | `Get-WindowsOptionalFeature -Online \| Select FeatureName, State` |
| Turn on Windows Sandbox (to test software) | `dism /online /enable-feature /featurename:Containers-DisposableClientVM /all`<br><sub>Pro or Enterprise; restart afterwards</sub> | `Enable-WindowsOptionalFeature -Online -FeatureName Containers-DisposableClientVM -All` |
| Turn a feature off | `dism /online /disable-feature /featurename:Containers-DisposableClientVM` | `Disable-WindowsOptionalFeature -Online -FeatureName Containers-DisposableClientVM` |
| List RSAT and other optional tools | `dism /online /get-capabilities \| findstr Rsat`<br><sub>these download from Windows Update</sub> | `Get-WindowsCapability -Online -Name Rsat* \| Select Name, State` |
| Add Active Directory tools (RSAT) | `dism /online /add-capability /capabilityname:Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0` | `Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0`<br><sub>work PCs may need IT to allow Windows Update downloads</sub> |

> **Official documentation** (Microsoft Learn)
> - winget: [overview](https://learn.microsoft.com/en-us/windows/package-manager/winget/), [install](https://learn.microsoft.com/en-us/windows/package-manager/winget/install), [show](https://learn.microsoft.com/en-us/windows/package-manager/winget/show), [upgrade](https://learn.microsoft.com/en-us/windows/package-manager/winget/upgrade), [pin](https://learn.microsoft.com/en-us/windows/package-manager/winget/pinning), [export](https://learn.microsoft.com/en-us/windows/package-manager/winget/export), [import](https://learn.microsoft.com/en-us/windows/package-manager/winget/import)
> - .msi and .exe installers: [msiexec switches](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/msiexec), [MSI exit codes](https://learn.microsoft.com/en-us/windows/win32/msi/error-codes), [Start-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process?view=powershell-5.1)
> - Checking downloads: [Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-5.1), [certutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil), [Get-AuthenticodeSignature](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-authenticodesignature?view=powershell-5.1), [Unblock-File](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/unblock-file?view=powershell-5.1)
> - PowerShell modules: [PowerShell Gallery](https://learn.microsoft.com/en-us/powershell/gallery/overview), [Install-Module](https://learn.microsoft.com/en-us/powershell/module/powershellget/install-module?view=powershellget-2.x), [Save-Module](https://learn.microsoft.com/en-us/powershell/module/powershellget/save-module?view=powershellget-2.x)
> - Windows features: [turn features on or off with DISM](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/enable-or-disable-windows-features-using-dism), [DISM capabilities](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/dism-capabilities-package-servicing-command-line-options), [Enable-WindowsOptionalFeature](https://learn.microsoft.com/en-us/powershell/module/dism/enable-windowsoptionalfeature), [Add-WindowsCapability](https://learn.microsoft.com/en-us/powershell/module/dism/add-windowscapability), [RSAT](https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/remote-server-administration-tools), [install Windows Sandbox](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-install)

> **Handy PowerShell aliases**
>
> gps → Get-Process  
> spps → Stop-Process  
> gsv → Get-Service

---

## Part 3: Network troubleshooting

*Reachability, IP and DNS checks, open ports, stack resets, and finding a hostname from an IP or MAC address. Run as administrator for fixes and captures.*

### 16. Network troubleshooting

**Reachability**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Ping (continuous) | `ping -t host`<br><sub>Ctrl+C to stop</sub> | `Test-Connection host -Count 100` |
| Test a TCP port | *not built in* | `Test-NetConnection host -Port 443`<br><sub>alias: tnc</sub> |
| Trace the path | `tracert host` | `Test-NetConnection host -TraceRoute` |
| Per-hop packet loss | `pathping host` | `pathping host` |
| MTU test (1500) | `ping host -f -l 1472`<br><sub>"needs to be fragmented" means the path MTU is lower</sub> | `ping host -f -l 1472` |

**IP configuration**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Full IP, DNS and DHCP info | `ipconfig /all` | `Get-NetIPConfiguration` |
| Renew DHCP lease | `ipconfig /release`<br>`ipconfig /renew` | `ipconfig /release`<br>`ipconfig /renew`<br><sub>no cmdlet for this; use ipconfig</sub> |
| Adapter status and speed | `netsh interface show interface` | `Get-NetAdapter` |
| Routing table | `route print` | `Get-NetRoute` |
| ARP table | `arp -a` | `Get-NetNeighbor` |
| Wi-Fi signal, SSID and channel | `netsh wlan show interfaces` | `netsh wlan show interfaces` |

**DNS**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Look up a name | `nslookup host` | `Resolve-DnsName host` |
| Ask a specific DNS server | `nslookup host 8.8.8.8` | `Resolve-DnsName host -Server 8.8.8.8` |
| Look up a record type | `nslookup -type=MX domain` | `Resolve-DnsName domain -Type MX` |
| Flush the DNS cache | `ipconfig /flushdns` | `Clear-DnsClientCache` |
| View the DNS cache | `ipconfig /displaydns` | `Get-DnsClientCache` |
| DNS servers in use | `ipconfig /all` | `Get-DnsClientServerAddress` |

**Connections and ports**

| Action | CMD | PowerShell |
| --- | --- | --- |
| All connections with PID | `netstat -ano` | `Get-NetTCPConnection` |
| What is listening | `netstat -ano \| findstr LISTENING` | `Get-NetTCPConnection -State Listen` |
| Who owns port 443 | `netstat -ano \| findstr :443`<br>`tasklist /FI "PID eq 1234"` | `Get-NetTCPConnection -LocalPort 443`<br>`Get-Process -Id 1234` |

**Fixes and capture (run as administrator)**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Bounce an adapter | `netsh interface set interface "Ethernet" disable`<br>`netsh interface set interface "Ethernet" enable` | `Restart-NetAdapter -Name "Ethernet"` |
| Reset the network stack | `netsh winsock reset`<br>`netsh int ip reset`<br><sub>reboot afterwards</sub> | `netsh winsock reset`<br>`netsh int ip reset` |
| Check the system proxy | `netsh winhttp show proxy` | `netsh winhttp show proxy` |
| Firewall profile status | `netsh advfirewall show allprofiles` | `Get-NetFirewallProfile` |
| Packet capture | `netsh trace start capture=yes tracefile=C:\temp\cap.etl`<br>`netsh trace stop` | `netsh trace start capture=yes tracefile=C:\temp\cap.etl`<br>`netsh trace stop` |

### 17. Get-NetAdapter and related sub-commands

**Look at adapters**

| Action | CMD | PowerShell |
| --- | --- | --- |
| List all adapters | `netsh interface show interface` | `Get-NetAdapter` |
| One adapter by name | `netsh interface show interface name="Ethernet"` | `Get-NetAdapter -Name "Ethernet"`<br><sub>wildcards work: -Name "Wi*"</sub> |
| Physical adapters only (hide virtual and VPN) | *not built in* | `Get-NetAdapter -Physical` |
| Include hidden adapters | *not built in* | `Get-NetAdapter -IncludeHidden` |
| Only connected adapters | `netsh interface show interface \| findstr Connected` | `Get-NetAdapter \| Where-Object Status -eq "Up"` |
| Pick the columns you want | *not built in* | `Get-NetAdapter \| Select Name, Status, LinkSpeed, MacAddress` |
| Every property of one adapter | `ipconfig /all` | `Get-NetAdapter -Name "Ethernet" \| Format-List *` |
| MAC addresses | `getmac /v` | `Get-NetAdapter \| Select Name, MacAddress` |
| Link speed and duplex | *not built in* | `Get-NetAdapter \| Select Name, LinkSpeed, FullDuplex` |
| Driver version and date | *not built in* | `Get-NetAdapter \| Select Name, DriverVersionString, DriverDate` |
| IP addresses on one adapter | `netsh interface ip show config name="Ethernet"` | `Get-NetIPAddress -InterfaceAlias "Ethernet"` |

**Statistics and settings**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Traffic counters (bytes, packets, errors) | `netstat -e` | `Get-NetAdapterStatistics` |
| Driver settings (speed and duplex, jumbo frames, power saving) | *not built in* | `Get-NetAdapterAdvancedProperty -Name "Ethernet"` |
| Protocol bindings (IPv4, IPv6, file sharing) | *not built in* | `Get-NetAdapterBinding -Name "Ethernet"` |
| Hardware info (PCI bus and slot) | *not built in* | `Get-NetAdapterHardwareInfo` |

**Change an adapter (run as administrator)**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Disable | `netsh interface set interface "Ethernet" disable` | `Disable-NetAdapter -Name "Ethernet" -Confirm:$false` |
| Enable | `netsh interface set interface "Ethernet" enable` | `Enable-NetAdapter -Name "Ethernet"` |
| Restart | *disable, then enable* | `Restart-NetAdapter -Name "Ethernet"` |
| Rename | `netsh interface set interface name="Ethernet" newname="LAN"` | `Rename-NetAdapter -Name "Ethernet" -NewName "LAN"` |
| Open adapter settings (GUI) | `ncpa.cpl` | `ncpa.cpl` |

### 18. nslookup sub-commands

> **Two ways to run it.** Type `nslookup` on its own to open interactive mode: you get a `>` prompt, and the sub-commands below are typed there, one per line. Or put the option on the command line, as in `nslookup -type=MX domain`. PowerShell has no interactive mode, so the right column shows the `Resolve-DnsName` option that does the same job. nslookup always asks DNS directly and ignores the hosts file, which is why it can disagree with ping.

**Start, get help, leave**

| Action | nslookup | PowerShell equivalent |
| --- | --- | --- |
| Enter interactive mode | `nslookup` | *no interactive mode* |
| List the sub-commands | `help`<br><sub>or ? at the > prompt</sub> | `Get-Help Resolve-DnsName -Full` |
| Leave interactive mode | `exit` | *not needed* |

**Choose the DNS server and record type (type these at the > prompt)**

| Action | nslookup | PowerShell equivalent |
| --- | --- | --- |
| Switch DNS server | `server 8.8.8.8`<br><sub>one-line form: nslookup host 8.8.8.8</sub> | `Resolve-DnsName host -Server 8.8.8.8` |
| Pick a record type, then type the name | `set type=MX`<br><sub>types: A, AAAA, MX, NS, TXT, SOA, CNAME, PTR, SRV, ANY</sub> | `Resolve-DnsName domain -Type MX` |
| Mail servers | `set type=MX` | `Resolve-DnsName domain -Type MX` |
| Name servers | `set type=NS` | `Resolve-DnsName domain -Type NS` |
| TXT records (SPF, DKIM, domain verification) | `set type=TXT` | `Resolve-DnsName domain -Type TXT` |
| Zone info (serial, refresh timers) | `set type=SOA` | `Resolve-DnsName domain -Type SOA` |
| Service records (for example, domain controllers) | `set type=SRV`<br><sub>then: _ldap._tcp.dc._msdcs.corp.local</sub> | `Resolve-DnsName _ldap._tcp.dc._msdcs.corp.local -Type SRV` |
| Reverse lookup (IP to name) | `192.168.1.50`<br><sub>or set type=PTR with the reversed name</sub> | `Resolve-DnsName 192.168.1.50` |
| Everything the server will return | `set type=ANY`<br><sub>many servers refuse ANY queries</sub> | `Resolve-DnsName domain -Type ANY` |

**Options (set ...)**

| Action | nslookup | PowerShell equivalent |
| --- | --- | --- |
| Show the current settings | `set all` | *not built in* |
| Verbose answer (TTL, flags, sections) | `set debug`<br><sub>set d2 shows even more</sub> | `Resolve-DnsName host -DnsOnly \| Format-List *` |
| Set the default domain suffix | `set domain=corp.local` | *type the full name instead* |
| Turn recursion off (ask only that server) | `set norecurse`<br><sub>undo with set recurse</sub> | `Resolve-DnsName host -NoRecursion` |
| Use TCP instead of UDP | `set vc`<br><sub>undo with set novc</sub> | `Resolve-DnsName host -TcpOnly` |
| Change the timeout and retries | `set timeout=5`<br>`set retry=2` | `Resolve-DnsName host -QuickTimeout`<br><sub>shortens the timeout only</sub> |
| Skip the hosts file, LLMNR and NetBIOS | *always DNS only* | `Resolve-DnsName host -DnsOnly` |
| Zone transfer (list the whole zone) | `ls -d corp.local`<br><sub>usually refused unless the server allows transfers</sub> | *not built in* |

**One-line forms (no prompt needed)**

| Action | nslookup | PowerShell equivalent |
| --- | --- | --- |
| Record type | `nslookup -type=TXT domain` | `Resolve-DnsName domain -Type TXT` |
| Verbose answer | `nslookup -debug host` | `Resolve-DnsName host \| Format-List *` |
| Timeout and retries | `nslookup -timeout=5 -retry=2 host` | `Resolve-DnsName host -QuickTimeout` |

### 19. Hostname from an IP or MAC address

**IP address to hostname**

| Action | CMD | PowerShell |
| --- | --- | --- |
| Reverse DNS lookup | `nslookup 192.168.1.50` | `Resolve-DnsName 192.168.1.50` |
| Resolve using the OS resolver | `ping -a 192.168.1.50` | `[System.Net.Dns]::GetHostEntry("192.168.1.50").HostName` |
| NetBIOS name (Windows hosts) | `nbtstat -A 192.168.1.50`<br><sub>needs UDP 137 open</sub> | `nbtstat -A 192.168.1.50` |
| Ask the machine itself | *not built in* | `(Get-CimInstance Win32_ComputerSystem -ComputerName 192.168.1.50).Name`<br><sub>needs admin rights and WinRM or DCOM</sub> |
| This machine's own name | `hostname` | `hostname` |

**MAC address to hostname (find the IP first, then resolve it)**

| Action | CMD | PowerShell |
| --- | --- | --- |
| 1. Fill the ARP table | `ping 192.168.1.50`<br><sub>or ping the whole subnet</sub> | `Test-Connection 192.168.1.50 -Count 1` |
| 2. Find the IP for a MAC | `arp -a \| findstr -i "aa-bb-cc-dd-ee-ff"` | `Get-NetNeighbor -AddressFamily IPv4 \| Where-Object LinkLayerAddress -eq "AA-BB-CC-DD-EE-FF"` |
| 3. Turn that IP into a name | `nslookup <ip>` | `Resolve-DnsName <ip>` |
| All three steps in one line | *not built in* | `Get-NetNeighbor -AddressFamily IPv4 \| Where-Object LinkLayerAddress -eq "AA-BB-CC-DD-EE-FF" \| ForEach-Object { Resolve-DnsName $_.IPAddress }` |
| DHCP server lease (works across subnets) | *not built in* | `Get-DhcpServerv4Lease -ComputerName <dhcp-server> -ScopeId 192.168.1.0 \| Where-Object ClientId -match "aa-bb-cc-dd-ee-ff"`<br><sub>needs the DHCP RSAT module</sub> |

> **When a lookup comes back empty**
> - ARP only sees the local subnet. From another subnet you get your router's MAC, not the device's, so use the DHCP lease or the router or firewall's lease table.
> - Windows writes MAC addresses with dashes, as in aa-bb-cc-dd-ee-ff, not colons.
> - nslookup returns nothing if the device has no PTR record, and nbtstat returns nothing if NetBIOS is disabled or blocked. When both fail, the DHCP lease is usually the best source.

> **Handy PowerShell aliases**
>
> tnc → Test-NetConnection
