# PowerShell and CMD Sysadmin Cheat Sheet

Everyday Windows admin commands side by side in **CMD** and **PowerShell**. **[View the styled version](https://rman90.github.io/playbooks/cli-cheatsheets/powershell-cmd-sysadmin/powershell-cmd-sysadmin-cheat-sheet.html)** on GitHub Pages.

## Contents

- [Part 1: Files and text](#part-1-files-and-text)
  - [1. Navigating directories and drives](#1-navigating-directories-and-drives)
  - [2. Listing files and folders](#2-listing-files-and-folders)
  - [3. Viewing file contents](#3-viewing-file-contents)
  - [4. Searching and parsing text](#4-searching-and-parsing-text)
  - [5. Opening files in a text editor](#5-opening-files-in-a-text-editor)
  - [6. Redirection, piping and shortcuts](#6-redirection-piping-and-shortcuts)
- [Part 2: Sysadmin workflows](#part-2-sysadmin-workflows)
  - [7. Processes (Task Manager) and uptime](#7-processes-task-manager-and-uptime)
  - [8. CPU, memory and RAM](#8-cpu-memory-and-ram)
  - [9. Services (start, stop, restart)](#9-services-start-stop-restart)
  - [10. Users and sessions](#10-users-and-sessions)
- [Part 3: Network troubleshooting](#part-3-network-troubleshooting)
  - [11. Network troubleshooting](#11-network-troubleshooting)
  - [12. Get-NetAdapter and related sub-commands](#12-get-netadapter-and-related-sub-commands)
  - [13. nslookup sub-commands](#13-nslookup-sub-commands)
  - [14. Hostname from an IP or MAC address](#14-hostname-from-an-ip-or-mac-address)

---

## Part 1: Files and text

*Moving through folders, listing files, viewing and searching text*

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

### 6. Redirection, piping and shortcuts

| Action | CMD | PowerShell |
| --- | --- | --- |
| Send output to a file (overwrite) | `command > out.txt` | `command > out.txt` |
| Append output to a file | `command >> out.txt` | `command >> out.txt` |
| Pipe output into another command | `dir \| findstr .txt` | `Get-ChildItem \| Where-Object Name -like "*.txt"` |
| Copy output to the clipboard | `dir \| clip` | `Get-ChildItem \| Set-Clipboard` |
| Browse command history | `doskey /history`<br><sub>or the up and down arrow keys</sub> | `Get-History`<br><sub>or the up and down arrow keys</sub> |
| Auto-complete a path | `Tab` | `Tab`<br><sub>press again to cycle matches</sub> |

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

*Processes, CPU and memory, services (start, stop, restart), users and sessions. Run as administrator for anything that changes state.*

### 7. Processes (Task Manager) and uptime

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

### 8. CPU, memory and RAM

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

### 9. Services (start, stop, restart)

| Action | CMD | PowerShell |
| --- | --- | --- |
| List all services | `sc query`<br><sub>or: net start (running only)</sub> | `Get-Service`<br><sub>alias: gsv</sub> |
| Check one service's status | `sc query spooler` | `Get-Service spooler` |
| Start a service | `net start spooler` | `Start-Service spooler` |
| Stop a service | `net stop spooler` | `Stop-Service spooler` |
| Restart a service | `net stop spooler && net start spooler` | `Restart-Service spooler` |
| Change startup type | `sc config spooler start= auto`<br><sub>the space after start= is required</sub> | `Set-Service spooler -StartupType Automatic` |
| Open Services console (GUI) | `services.msc` | `services.msc` |

### 10. Users and sessions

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

> **Handy PowerShell aliases**
>
> gps → Get-Process  
> spps → Stop-Process  
> gsv → Get-Service

---

## Part 3: Network troubleshooting

*Reachability, IP and DNS checks, open ports, stack resets, and finding a hostname from an IP or MAC address. Run as administrator for fixes and captures.*

### 11. Network troubleshooting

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

### 12. Get-NetAdapter and related sub-commands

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

### 13. nslookup sub-commands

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

### 14. Hostname from an IP or MAC address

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
