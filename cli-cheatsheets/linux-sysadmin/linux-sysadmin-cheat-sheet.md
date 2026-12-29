# Linux Sysadmin Cheat Sheet

Everyday Linux admin commands, with the common form next to the most useful options and variations. **[View the styled version](https://rman90.github.io/playbooks/cli-cheatsheets/linux-sysadmin/linux-sysadmin-cheat-sheet.html)** on GitHub Pages.

## Contents

- [Part 1: Files and text](#part-1-files-and-text)
  - [1. Navigating directories](#1-navigating-directories)
  - [2. Listing and finding files](#2-listing-and-finding-files)
  - [3. Viewing file contents](#3-viewing-file-contents)
  - [4. Searching and parsing text](#4-searching-and-parsing-text)
  - [5. Editing files](#5-editing-files)
  - [6. Vim guide](#6-vim-guide)
  - [7. Copy, move, delete and permissions](#7-copy-move-delete-and-permissions)
  - [8. Redirection, piping and shortcuts](#8-redirection-piping-and-shortcuts)
- [Part 2: Sysadmin workflows](#part-2-sysadmin-workflows)
  - [9. Processes and uptime](#9-processes-and-uptime)
  - [10. CPU, memory and disk](#10-cpu-memory-and-disk)
  - [11. Services (start, stop, restart)](#11-services-start-stop-restart)
  - [12. Users and sessions](#12-users-and-sessions)
  - [13. Logs](#13-logs)
  - [14. Installing, updating and removing software](#14-installing-updating-and-removing-software)
- [Part 3: Network troubleshooting](#part-3-network-troubleshooting)
  - [15. Network troubleshooting](#15-network-troubleshooting)
  - [16. The ip command and older equivalents](#16-the-ip-command-and-older-equivalents)
  - [17. dig options](#17-dig-options)
  - [18. Hostname from an IP or MAC address](#18-hostname-from-an-ip-or-mac-address)

---

## Part 1: Files and text

*Moving through folders, listing files, viewing, searching and editing text, with a Vim guide*

### 1. Navigating directories

| Action | Command | More options |
| --- | --- | --- |
| Show current directory | `pwd` | `pwd -P`<br><sub>resolves symlinks to the real path</sub> |
| Change directory | `cd /path/to/dir` | `cd -`<br><sub>jump back to the previous directory</sub> |
| Go up one level | `cd ..` | `cd ../..`<br><sub>up two levels</sub> |
| Go to the root of the filesystem | `cd /` |   |
| Go to your home folder | `cd ~`<br><sub>or just cd on its own</sub> | `cd ~alice`<br><sub>another user's home</sub> |
| Bookmark a folder, then return | `pushd /path`<br><sub>later: popd</sub> | `dirs -v`<br><sub>show the bookmark stack</sub> |

### 2. Listing and finding files

| Action | Command | More options |
| --- | --- | --- |
| List current folder | `ls` | `ls -lh`<br><sub>long format, human-readable sizes</sub> |
| Include hidden files | `ls -a` | `ls -lah` |
| List every subfolder too | `ls -R` | `tree -L 2`<br><sub>may need installing</sub> |
| Filter by pattern or extension | `ls *.log` | `find . -name "*.log"` |
| Sort by last modified | `ls -lt` | `ls -ltr`<br><sub>oldest first, newest at the bottom</sub> |
| Sort by size | `ls -lS` | `du -sh * \| sort -h`<br><sub>includes folder sizes</sub> |
| Find a file anywhere by name | `find / -name "file.txt" 2>/dev/null` | `locate file.txt`<br><sub>needs plocate or mlocate; refresh with sudo updatedb</sub> |
| Files changed recently | `find . -mtime -1`<br><sub>last 24 hours</sub> | `find . -mmin -30`<br><sub>last 30 minutes</sub> |

### 3. Viewing file contents

| Action | Command | More options |
| --- | --- | --- |
| Print the whole file | `cat file.txt` | `cat -n file.txt`<br><sub>with line numbers</sub> |
| Page through one screen at a time | `less file.txt`<br><sub>q quits, / searches</sub> | `less +F file.txt`<br><sub>follow mode; Ctrl+C to stop following</sub> |
| First or last N lines | `head -n 20 file.txt`<br>`tail -n 20 file.txt` | `sed -n '10,20p' file.txt`<br><sub>lines 10 to 20 only</sub> |
| Live-follow a growing log file | `tail -f file.log` | `tail -F file.log`<br><sub>keeps following after log rotation</sub> |
| Count the lines in a file | `wc -l file.txt` | `wc -w file.txt`<br><sub>count words instead</sub> |
| What kind of file is this? | `file file.txt` | `stat file.txt`<br><sub>size, permissions and timestamps</sub> |

### 4. Searching and parsing text

| Action | Command | More options |
| --- | --- | --- |
| Find a string in a file | `grep "text" file.txt` | `grep -n "text" file.txt`<br><sub>show line numbers</sub> |
| Case-insensitive search | `grep -i "text" file.txt` | `grep -c "text" file.txt`<br><sub>count matches only</sub> |
| Search folders recursively | `grep -r "text" /var/log` | `grep -rl "text" .`<br><sub>file names only</sub> |
| Search using a regex pattern | `grep -E "^(ERROR\|WARN)" file.txt` | `grep -P "\d{3}" file.txt`<br><sub>Perl-style regex</sub> |
| Search for an exact literal phrase | `grep -F "a.b*c" file.txt` | `grep -w "word" file.txt`<br><sub>whole words only</sub> |
| Exclude matching lines | `grep -v "DEBUG" file.txt` |   |
| Show lines around each match | `grep -C 3 "text" file.txt` | `grep -A 5 "text" file.txt`<br><sub>-A after, -B before</sub> |
| Pull out one column | `awk '{print $1}' file.txt` | `cut -d: -f1 /etc/passwd`<br><sub>split on a delimiter</sub> |
| Find and replace | `sed 's/old/new/g' file.txt` | `sed -i.bak 's/old/new/g' file.txt`<br><sub>edits in place and keeps a .bak copy</sub> |
| Count unique lines | `sort file.txt \| uniq -c` | `sort file.txt \| uniq -c \| sort -rn \| head`<br><sub>most common first</sub> |

### 5. Editing files

| Action | Command | More options |
| --- | --- | --- |
| Open in nano (easiest) | `nano file.txt`<br><sub>Ctrl+O saves, Ctrl+X exits</sub> | `sudo nano /etc/hosts`<br><sub>system files need sudo</sub> |
| Open in vim | `vim file.txt`<br><sub>i to type, Esc then :wq to save and quit; full Vim guide below</sub> | `:q!`<br><sub>quit without saving</sub> |
| Edit a system file safely | `sudoedit /etc/ssh/sshd_config` | `sudo visudo`<br><sub>always use this for the sudoers file</sub> |
| Create an empty file | `touch newfile.txt` | `> newfile.txt`<br><sub>creates it, or empties an existing file</sub> |
| Open in VS Code | `code file.txt` | `code .`<br><sub>opens the current folder</sub> |

### 6. Vim guide

> **Vim has modes**
> - Vim opens in **Normal mode**, where every key is a command, not text. Press `i` to type (Insert mode) and `Esc` to go back.
> - In Normal mode, `:` opens the command line at the bottom for commands like `:w` (save) and `:q` (quit).
> - **Stuck?** Press `Esc` twice, then `:q!` and Enter to quit without saving.
> - Commands combine an action with a motion and a count: `d` (delete) + `w` (word) = `dw`, `3dd` deletes 3 lines, and `ciw` changes the word under the cursor.
> - Run `vimtutor` in the terminal for a 30-minute hands-on lesson.

**Open, save and quit**

| Action | Keys or command | More options |
| --- | --- | --- |
| Install the full vim | `sudo apt install vim`<br><sub>Debian/Ubuntu; minimal installs may only have vi</sub> | `sudo dnf install vim-enhanced`<br><sub>RHEL/Fedora; vim-minimal only gives you vi</sub> |
| Open a file | `vim file.txt` | `vim +42 file.txt`<br><sub>opens at line 42</sub> |
| Open at the first match | `vim +/ERROR app.log` | `view app.log`<br><sub>read-only, same as vim -R</sub> |
| Save | `:w` | `:w copy.txt`<br><sub>save a copy under a new name</sub> |
| Save and quit | `:wq` | `:x`<br>`ZZ`<br><sub>same, but only writes if something changed</sub> |
| Quit | `:q`<br><sub>refuses if there are unsaved changes</sub> | `:q!`<br>`ZQ`<br><sub>quit and throw the changes away</sub> |
| Save and quit every open file | `:wqa` | `:qa!`<br><sub>quit them all without saving</sub> |
| Throw away changes since the last save | `:e!`<br><sub>reloads the file from disk</sub> |   |
| Open another file | `:e other.txt` | `:Explore`<br><sub>browse the folder; Enter opens a file</sub> |
| Forgot sudo on a system file | `:w !sudo tee % > /dev/null`<br><sub>Vim only, not Neovim; then quit with :q!</sub> | `sudoedit /etc/file`<br><sub>the safer habit next time</sub> |

**Moving around (Normal mode)**

| Action | Keys or command | More options |
| --- | --- | --- |
| Left, down, up, right | `h j k l`<br><sub>the arrow keys work too</sub> | `5j`<br><sub>5 lines down; most moves take a count</sub> |
| Next word, back a word, end of word | `w b e` | `W B E`<br><sub>the same, but only spaces split words</sub> |
| Start or end of the line | `0`<br>`$` | `^`<br><sub>first non-blank character</sub> |
| Top or bottom of the file | `gg`<br>`G` | `42G`<br>`:42`<br><sub>go to line 42</sub> |
| Page down or up | `Ctrl+f`<br>`Ctrl+b` | `Ctrl+d`<br>`Ctrl+u`<br><sub>half a page</sub> |
| Top, middle or bottom of the screen | `H M L` | `zz`<br><sub>scroll so the cursor line is in the middle</sub> |
| Matching bracket | `%`<br><sub>jumps between ( and ), [ and ], or braces</sub> |   |
| Back to where you were | `Ctrl+o`<br><sub>Ctrl+i goes forward again</sub> | `g;`<br><sub>go to the last change</sub> |
| Show line numbers | `:set number` | `:set relativenumber`<br><sub>distance from the cursor, handy with counts</sub> |

**Typing text (Insert mode)**

| Action | Keys or command | More options |
| --- | --- | --- |
| Insert before the cursor | `i` | `I`<br><sub>at the start of the line</sub> |
| Append after the cursor | `a` | `A`<br><sub>at the end of the line</sub> |
| Start a new line | `o`<br><sub>below</sub> | `O`<br><sub>above</sub> |
| Back to Normal mode | `Esc` | `Ctrl+[`<br><sub>same as Esc</sub> |
| Replace characters | `r`<br><sub>replaces one character, then you're back in Normal mode</sub> | `R`<br><sub>type over the text until you press Esc</sub> |
| Paste into the terminal without the indents piling up | `:set paste`<br><sub>older vim; turn off with :set nopaste</sub> |   |

**Editing (Normal mode)**

| Action | Keys or command | More options |
| --- | --- | --- |
| Delete a character | `x`<br><sub>under the cursor</sub> | `X`<br><sub>before the cursor</sub> |
| Delete a line | `dd` | `3dd`<br><sub>3 lines</sub> |
| Delete a word | `dw`<br><sub>from the cursor to the next word</sub> | `diw`<br><sub>the whole word, wherever the cursor is in it</sub> |
| Delete to the end or start of the line | `D`<br><sub>to the end</sub> | `d0`<br><sub>to the start</sub> |
| Change text (delete, then type) | `cw`<br><sub>to the end of the word</sub> | `ciw`<br>`ci"`<br><sub>the whole word; everything inside the quotes</sub> |
| Change the whole line | `cc` | `C`<br><sub>from the cursor to the end of the line</sub> |
| Copy (yank) | `yy`<br><sub>the whole line</sub> | `3yy`<br>`yw`<br><sub>3 lines; one word</sub> |
| Paste | `p`<br><sub>after the cursor, or below for whole lines</sub> | `P`<br><sub>before the cursor, or above</sub> |
| Undo or redo | `u`<br>`Ctrl+r` | `:earlier 5m`<br><sub>back to how the file was 5 minutes ago</sub> |
| Repeat the last change | `.` |   |
| Join the next line onto this one | `J` |   |
| Indent or unindent the line | `>>`<br>`<<` | `gg=G`<br><sub>re-indent the whole file</sub> |
| Change case | `~`<br><sub>flips the character under the cursor</sub> | `gUiw`<br>`guu`<br><sub>word to upper case; line to lower case</sub> |
| Add to or subtract from a number | `Ctrl+a`<br><sub>the number at or after the cursor</sub> | `Ctrl+x`<br><sub>subtract</sub> |

**Visual mode (select, then act)**

| Action | Keys or command | More options |
| --- | --- | --- |
| Select characters or whole lines | `v`<br><sub>move to select, then d deletes, y copies, c changes, > indents</sub> | `V`<br><sub>whole lines</sub> |
| Select everything | `ggVG`<br><sub>then y to copy it or d to delete it</sub> | `gv`<br><sub>select the last selection again</sub> |
| Comment out several lines | `Ctrl+v`<br>`2j`<br>`I#`<br>`Esc`<br><sub>select a column on 3 lines and type # on all of them</sub> | `:10,20s/^/#/`<br><sub>the same for lines 10 to 20</sub> |
| Uncomment them | `Ctrl+v`<br>`2j`<br>`x`<br><sub>select the # column and delete it</sub> | `:10,20s/^#//`<br><sub>lines 10 to 20</sub> |
| Replace only in the selection | `:'<,'>s/old/new/g`<br><sub>press : with text selected and vim types the '&lt;,'> part</sub> |   |

**Search and replace**

| Action | Keys or command | More options |
| --- | --- | --- |
| Search forward or backward | `/text`<br>`?text` | `n`<br>`N`<br><sub>next or previous match</sub> |
| Search for the word under the cursor | `*`<br><sub>forward</sub> | `#`<br><sub>backward</sub> |
| Ignore case | `/text\c`<br><sub>just for this search</sub> | `:set ignorecase smartcase`<br><sub>ignore case unless you type a capital</sub> |
| Clear the search highlighting | `:noh` |   |
| Replace in the whole file | `:%s/old/new/g` | `:%s/old/new/gc`<br><sub>asks each time: y yes, n no, a all, q stop</sub> |
| Replace on this line or a range | `:s/old/new/g`<br><sub>current line only</sub> | `:10,20s/old/new/g`<br><sub>lines 10 to 20</sub> |
| Replace text that contains slashes | `:%s#/var/log#/srv/log#g`<br><sub>any character can stand in for / as the separator</sub> |   |
| Case-insensitive replace | `:%s/old/new/gi` |   |
| Delete every line that matches | `:g/DEBUG/d` | `:v/ERROR/d`<br><sub>keep only the lines that match</sub> |
| Strip trailing spaces | `:%s/\s\+$//e`<br><sub>the e flag means no error if there are none</sub> |   |

**Files, windows and tabs**

| Action | Keys or command | More options |
| --- | --- | --- |
| Split the screen | `:sp file.txt`<br><sub>one above the other</sub> | `:vsp file.txt`<br><sub>side by side</sub> |
| Move between splits | `Ctrl+w w`<br><sub>next split</sub> | `Ctrl+w h/j/k/l`<br><sub>left, down, up or right</sub> |
| Close a split | `:q` | `Ctrl+w o`<br><sub>close all the others</sub> |
| Tabs | `:tabe file.txt`<br><sub>open a file in a new tab</sub> | `gt`<br>`gT`<br><sub>next or previous tab</sub> |
| Compare two files | `vimdiff old.conf new.conf`<br><sub>the differences are highlighted</sub> | `]c`<br>`[c`<br>`do`<br>`dp`<br><sub>next or previous change; take the change from the other file, or push it there</sub> |
| Run a shell command | `:!ls -l` | `:r !date`<br><sub>insert the command's output</sub> |
| Insert another file | `:r other.txt` |   |

**Settings and sysadmin tips**

| Action | Keys or command | More options |
| --- | --- | --- |
| Syntax colours | `:syntax on` | `:set list`<br><sub>show tabs and line endings</sub> |
| Indent with spaces instead of tabs | `:set expandtab tabstop=2 shiftwidth=2`<br><sub>2 suits YAML; Python normally uses 4</sub> | `:retab`<br><sub>turn existing tabs into spaces</sub> |
| Remove Windows line endings (^M) | `:set ff=unix`<br><sub>then :w</sub> | `:%s/\r//g`<br><sub>if ^M still shows on some lines</sub> |
| Stop long lines wrapping | `:set nowrap` | `:set wrap`<br><sub>wrap them again</sub> |
| Keep settings permanently | `vim ~/.vimrc`<br><sub>one setting per line, without the colon</sub> | `syntax on`<br>`set number`<br>`set ignorecase smartcase`<br><sub>example lines</sub> |
| Record and replay a macro | `qa`<br>`q`<br><sub>qa records your keys into a; q stops</sub> | `@a`<br>`5@a`<br><sub>replay once, or 5 times</sub> |
| Sort lines | `:sort` | `:sort u`<br>`:sort n`<br><sub>and remove duplicates; sort by number</sub> |
| "Swap file already exists" message | `O`<br><sub>open read-only; someone may be editing it</sub> | `R`<br><sub>recover changes that weren't saved</sub> |
| Recover after a crash or dropped SSH session | `vim -r file.txt`<br><sub>then save and delete the leftover .file.txt.swp</sub> | `vim -r`<br><sub>list the swap files that can be recovered</sub> |
| Make vim your default editor | `export EDITOR=vim`<br><sub>add it to ~/.bashrc; used by crontab -e, sudoedit and git</sub> | `sudo update-alternatives --config editor`<br><sub>Debian/Ubuntu system-wide default</sub> |
| Get help | `:help :s`<br><sub>help on any command; :q closes it</sub> | `vimtutor`<br>`:help quickref`<br><sub>30-minute lesson; one-page summary</sub> |

> **Official documentation**
> - Vim: [Vim help online](https://vimhelp.org/), [quick reference](https://vimhelp.org/quickref.txt.html), [user manual](https://vimhelp.org/usr_toc.txt.html), [search and replace](https://vimhelp.org/change.txt.html), [options](https://vimhelp.org/options.txt.html), [recovering after a crash](https://vimhelp.org/recover.txt.html), [vimdiff](https://vimhelp.org/diff.txt.html), [vim.org documentation](https://www.vim.org/docs.php)
> - Neovim: [Neovim user documentation](https://neovim.io/doc/user/)

### 7. Copy, move, delete and permissions

| Action | Command | More options |
| --- | --- | --- |
| Copy a file | `cp src.txt dst.txt` | `cp -a src/ dst/`<br><sub>whole folder, keeps permissions and timestamps</sub> |
| Move or rename | `mv old.txt new.txt` | `mv -i old.txt new.txt`<br><sub>asks before overwriting</sub> |
| Make a folder | `mkdir logs` | `mkdir -p a/b/c`<br><sub>creates parent folders too</sub> |
| Delete a file | `rm file.txt` | `rm -i file.txt`<br><sub>asks before each delete</sub> |
| Delete a folder | `rmdir dir`<br><sub>empty folders only</sub> | `rm -rf dir`<br><sub>no recycle bin and no undo; check the path twice</sub> |
| Change permissions | `chmod 644 file.txt` | `chmod +x script.sh`<br>`chmod -R u+rwX dir` |
| Change owner | `chown alice:alice file.txt` | `chown -R alice:alice dir` |
| Archive and extract | `tar -czf backup.tar.gz dir/` | `tar -xzf backup.tar.gz -C /dest` |

### 8. Redirection, piping and shortcuts

| Action | Command | More options |
| --- | --- | --- |
| Send output to a file (overwrite) | `command > out.txt` |   |
| Append output to a file | `command >> out.txt` |   |
| Save errors too | `command 2> errors.txt` | `command > all.txt 2>&1`<br><sub>output and errors in one file</sub> |
| Throw output away | `command > /dev/null 2>&1` |   |
| Pipe output into another command | `ls \| grep .txt` | `ps aux \| grep nginx \| wc -l` |
| Show output and save it | `command \| tee out.txt` | `echo text \| sudo tee /etc/file`<br><sub>write to a root-owned file</sub> |
| Run the next command only if... | `cmd1 && cmd2`<br><sub>...the first succeeded</sub> | `cmd1 \|\| cmd2`<br><sub>...the first failed</sub> |
| Browse command history | `history`<br><sub>or the up and down arrow keys</sub> | `Ctrl+R`<br><sub>search history as you type</sub> |
| Re-run the last command | `!!` | `sudo !!`<br><sub>re-run it as root</sub> |
| Auto-complete a path | `Tab` | `Tab Tab`<br><sub>lists every match</sub> |

> **Wildcards**
>
> `*` any run of characters · `?` exactly one character · `[abc]` one of these · `{a,b}` expands to both

> **Getting help**
>
> man ls → full manual (q quits)  
> ls --help → quick option list  
> apropos disk → find commands by keyword  
> type ls / which ls → where a command comes from

> **Keyboard shortcuts**
>
> Ctrl+C → stop the running command  
> Ctrl+Z → pause it (fg resumes)  
> Ctrl+L → clear the screen  
> Ctrl+A / Ctrl+E → start / end of line  
> Ctrl+D → log out

---

## Part 2: Sysadmin workflows

*Processes, CPU, memory and disk, services, users, logs, and installing software. Prefix with sudo for anything that changes state.*

### 9. Processes and uptime

> **ps vs. top** — `ps` takes a one-off snapshot of running processes, so it is good for scripts and grep. `top` (or the friendlier `htop`) is a live view that refreshes every few seconds, the closest thing to Task Manager. Rule of thumb: use ps to find something, top to watch something.

| Action | Command | More options |
| --- | --- | --- |
| List all running processes | `ps aux` | `ps -ef --forest`<br><sub>shows parent and child processes as a tree</sub> |
| Find a specific process | `pgrep -a nginx` | `ps aux \| grep [n]ginx`<br><sub>the brackets stop grep matching itself</sub> |
| Live process view (like Task Manager) | `top`<br><sub>q quits, M sorts by memory, P by CPU</sub> | `htop`<br><sub>may need installing</sub> |
| Top memory users | `ps aux --sort=-%mem \| head` |   |
| Top CPU users | `ps aux --sort=-%cpu \| head` |   |
| End a process by name | `pkill nginx` | `killall nginx` |
| End a process by PID | `kill 1234`<br><sub>asks it to exit cleanly (SIGTERM)</sub> | `kill -9 1234`<br><sub>forces it (SIGKILL); last resort</sub> |
| Run something in the background | `command &` | `nohup command &`<br><sub>keeps running after you log out</sub> |
| List and resume background jobs | `jobs` | `fg %1`<br>`bg %1` |
| Show uptime and load average | `uptime` | `w`<br><sub>also shows who is logged in</sub> |
| Show last boot time | `uptime -s` | `who -b` |
| Which process has a file open | `lsof /path/to/file` | `fuser -v /path/to/file` |

### 10. CPU, memory and disk

| Action | Command | More options |
| --- | --- | --- |
| CPU model and core count | `lscpu` | `nproc`<br><sub>number of cores only</sub> |
| Overall CPU usage | `top -bn1 \| head -5` | `mpstat 1 5`<br><sub>five 1-second samples; sysstat package</sub> |
| Total, used and free memory | `free -h` | `cat /proc/meminfo` |
| Memory and CPU over time | `vmstat 2 5` |   |
| Free disk space | `df -h` | `df -hT`<br><sub>also shows filesystem type</sub> |
| What is using the space | `du -sh /var/* \| sort -h` | `ncdu /`<br><sub>interactive; may need installing</sub> |
| Disks and partitions | `lsblk` | `sudo fdisk -l` |
| Disk I/O activity | `iostat -xz 2`<br><sub>sysstat package</sub> | `sudo iotop`<br><sub>per-process I/O</sub> |
| OS and kernel version | `uname -a` | `cat /etc/os-release`<br>`hostnamectl` |
| Hardware summary | `sudo lshw -short` | `sudo dmidecode -t system` |

### 11. Services (start, stop, restart)

| Action | Command | More options |
| --- | --- | --- |
| Check a service | `systemctl status nginx` | `systemctl is-active nginx`<br><sub>one-word answer, good for scripts</sub> |
| Start a service | `sudo systemctl start nginx` |   |
| Stop a service | `sudo systemctl stop nginx` |   |
| Restart a service | `sudo systemctl restart nginx` | `sudo systemctl reload nginx`<br><sub>re-reads config without dropping connections</sub> |
| Start at boot | `sudo systemctl enable nginx` | `sudo systemctl enable --now nginx`<br><sub>enable and start in one go</sub> |
| Don't start at boot | `sudo systemctl disable nginx` | `sudo systemctl mask nginx`<br><sub>blocks it from starting at all</sub> |
| List running services | `systemctl list-units --type=service --state=running` |   |
| List failed services | `systemctl --failed` |   |
| After editing a unit file | `sudo systemctl daemon-reload` |   |
| Older systems without systemd | `service nginx status` | `service --status-all`<br><sub>list every service</sub> |

### 12. Users and sessions

| Action | Command | More options |
| --- | --- | --- |
| Who am I | `whoami` | `id`<br><sub>user ID, group ID and all groups</sub> |
| Who is logged in now | `who` | `w`<br><sub>and what they are running</sub> |
| Login history | `last` | `sudo lastb`<br><sub>failed logins</sub> |
| Add a user | `sudo adduser alice`<br><sub>Debian/Ubuntu; interactive</sub> | `sudo useradd -m -s /bin/bash alice` |
| Set or reset a password | `sudo passwd alice` | `sudo chage -l alice`<br><sub>password expiry details</sub> |
| Add a user to a group | `sudo usermod -aG sudo alice`<br><sub>-a keeps existing groups; the admin group is wheel on RHEL</sub> | `groups alice`<br><sub>check their groups</sub> |
| Lock or unlock an account | `sudo usermod -L alice` | `sudo usermod -U alice` |
| Delete a user | `sudo deluser alice` | `sudo userdel -r alice`<br><sub>also removes their home folder</sub> |
| Switch to another user | `su - alice` | `sudo -i`<br><sub>root shell</sub> |
| Run one command as someone else | `sudo -u alice command` | `sudo -l`<br><sub>what am I allowed to run with sudo?</sub> |
| Log a user out | `sudo loginctl terminate-user alice` | `sudo pkill -KILL -u alice` |

### 13. Logs

| Action | Command | More options |
| --- | --- | --- |
| Everything since boot | `journalctl -b` | `journalctl -b -1`<br><sub>the previous boot</sub> |
| Follow logs live | `journalctl -f` | `tail -f /var/log/syslog`<br><sub>/var/log/messages on RHEL</sub> |
| One service only | `journalctl -u nginx` | `journalctl -u nginx --since "1 hour ago"` |
| Errors only | `journalctl -p err -b` |   |
| Kernel and hardware messages | `dmesg -T` | `journalctl -k` |
| Logins and sudo use | `sudo tail /var/log/auth.log`<br><sub>Debian/Ubuntu</sub> | `sudo tail /var/log/secure`<br><sub>RHEL/Fedora</sub> |
| Disk space used by logs | `journalctl --disk-usage` | `sudo journalctl --vacuum-time=7d`<br><sub>keep only 7 days</sub> |

### 14. Installing, updating and removing software

> **Best practices for installing software**
> 1. **Use your distro's package manager first.** Packages from the official repositories are signed, built for your release, and get security fixes along with the rest of the system. Software built from source or copied in by hand doesn't.
> 2. **Refresh, then check before you install.** Run `sudo apt update` first. `apt show` or `dnf info` shows the version and which repository it comes from, and a dry run lists everything that would be installed, upgraded or removed.
> 3. **Only add repositories you trust.** Packages from a repository install as root and can replace anything on the system. Use the vendor's official repository, keep its key in /etc/apt/keyrings with signed-by (`apt-key` is deprecated), and never switch off signature checks (`--allow-unauthenticated`, `--nogpgcheck`, `gpgcheck=0`).
> 4. **Check package files you download.** Get them from the vendor's site, compare the SHA256 hash and signature, read the install scripts, then install with `sudo apt install ./file.deb` or `sudo dnf install ./file.rpm` so dependencies are handled.
> 5. **Never pipe a script straight into a shell.** Instead of `curl ... | sudo sh`, download the script, read it, then run it.
> 6. **Use sudo for the package manager, not for everything.** Don't work in a root shell, and don't run `sudo pip install`: it can break tools the system relies on. Use the distro package, pipx or a virtual environment instead.
> 7. **Keep the system patched.** Install updates regularly, turn on automatic security updates, reboot when the kernel or core libraries are updated, and remove packages you no longer use.
> 8. **Test first and keep a way back.** Try big upgrades on a test VM or snapshot first, hold packages that must not change, and back up a server before you upgrade it.

**Find and check a package first**

| Action | Debian / Ubuntu (apt) | RHEL / Fedora (dnf) |
| --- | --- | --- |
| Refresh the package list | `sudo apt update`<br><sub>do this before installing or upgrading</sub> | `sudo dnf check-update`<br><sub>dnf also refreshes on its own</sub> |
| Search for a package | `apt search nginx` | `dnf search nginx` |
| Version, size and description | `apt show nginx` | `dnf info nginx` |
| Available versions and their repository | `apt policy nginx`<br><sub>apt list -a nginx lists every version</sub> | `dnf list --showduplicates nginx` |
| Dry run: see everything that would change | `apt install -s nginx`<br><sub>simulation only; nothing is installed</sub> | `sudo dnf install --assumeno nginx`<br><sub>shows the plan, then answers no</sub> |

**Install, update and remove**

| Action | Debian / Ubuntu (apt) | RHEL / Fedora (dnf) |
| --- | --- | --- |
| Install a package | `sudo apt install nginx` | `sudo dnf install nginx` |
| Install a specific version | `sudo apt install nginx=1.24.0-2ubuntu7`<br><sub>pick a version from apt list -a nginx</sub> | `sudo dnf install nginx-1.20.1`<br><sub>pick a version from dnf list --showduplicates nginx</sub> |
| Unattended install for scripts | `sudo DEBIAN_FRONTEND=noninteractive apt-get install -y nginx`<br><sub>apt-get is the stable choice in scripts; -y answers yes</sub> | `sudo dnf install -y nginx`<br><sub>-y answers yes to every prompt</sub> |
| Upgrade everything | `sudo apt update`<br>`sudo apt upgrade`<br><sub>full-upgrade also removes packages when it has to</sub> | `sudo dnf upgrade` |
| Upgrade one package | `sudo apt install --only-upgrade nginx` | `sudo dnf upgrade nginx` |
| Turn on automatic security updates | `sudo apt install unattended-upgrades`<br>`sudo dpkg-reconfigure -plow unattended-upgrades`<br><sub>already on by default on Ubuntu</sub> | `sudo dnf install dnf-automatic`<br>`sudo systemctl enable --now dnf-automatic.timer`<br><sub>set apply_updates = yes in /etc/dnf/automatic.conf; Fedora 41+: dnf5-plugin-automatic and dnf5-automatic.timer</sub> |
| Hold a package at its current version | `sudo apt-mark hold nginx`<br><sub>undo with apt-mark unhold; list with apt-mark showhold</sub> | `sudo dnf versionlock add nginx`<br><sub>RHEL 9: install python3-dnf-plugin-versionlock first; undo with versionlock delete</sub> |
| Remove a package | `sudo apt remove nginx` | `sudo dnf remove nginx` |
| Remove it and its config files | `sudo apt purge nginx`<br><sub>remove leaves the config files in /etc</sub> | *dnf remove saves changed config files as .rpmsave* |
| Remove unused dependencies | `sudo apt autoremove` | `sudo dnf autoremove` |
| Undo an install or upgrade | *no undo; see /var/log/apt/history.log* | `dnf history list`<br>`sudo dnf history undo 42`<br><sub>42 is the transaction ID from dnf history list</sub> |
| Is a reboot needed? | `ls /var/run/reboot-required`<br><sub>the file exists if a reboot is needed</sub> | `sudo dnf needs-restarting -r`<br><sub>dnf-utils package</sub> |

**What's installed**

| Action | Debian / Ubuntu (apt) | RHEL / Fedora (dnf) |
| --- | --- | --- |
| Is it installed? | `dpkg -l nginx` | `rpm -q nginx` |
| List installed packages | `apt list --installed` | `dnf list --installed` |
| Files a package installed | `dpkg -L nginx` | `rpm -ql nginx` |
| Which package owns this file | `dpkg -S /usr/sbin/nginx` | `rpm -qf /usr/sbin/nginx` |
| Which package provides a missing command | `apt-file search /usr/bin/dig`<br><sub>apt-file package; run sudo apt-file update first</sub> | `dnf provides /usr/bin/dig` |
| Check installed files haven't been changed | `dpkg -V nginx`<br><sub>no output means nothing has changed</sub> | `rpm -V nginx`<br><sub>no output means nothing has changed</sub> |

**Package files you downloaded**

| Action | Debian / Ubuntu (apt) | RHEL / Fedora (dnf) |
| --- | --- | --- |
| Check the file's hash | `sha256sum package.deb`<br><sub>compare with the hash on the vendor's site</sub> | `sha256sum package.rpm`<br><sub>sha256sum -c SHA256SUMS checks a whole checksum file</sub> |
| Check the signature | `gpg --verify SHA256SUMS.gpg SHA256SUMS`<br><sub>for vendors that sign their checksum file; import their key first</sub> | `rpm -K package.rpm`<br><sub>import the vendor's key first: sudo rpm --import KEY-URL</sub> |
| See the package details and files | `dpkg -I package.deb`<br>`dpkg -c package.deb` | `rpm -qip package.rpm`<br>`rpm -qlp package.rpm` |
| Read the scripts it runs as root | `dpkg-deb -e package.deb ./control`<br><sub>extracts preinst and postinst so you can read them</sub> | `rpm -qp --scripts package.rpm` |
| Install it with its dependencies | `sudo apt install ./package.deb`<br><sub>the ./ matters; dpkg -i skips dependencies</sub> | `sudo dnf install ./package.rpm` |

**Repositories (only add ones you trust)**

| Action | Debian / Ubuntu (apt) | RHEL / Fedora (dnf) |
| --- | --- | --- |
| List enabled repositories | `apt policy`<br><sub>every repository and its priority</sub> | `dnf repolist` |
| Add a vendor's repository | `curl -fsSL https://vendor.example/key.gpg \| sudo gpg --dearmor -o /etc/apt/keyrings/vendor.gpg`<br>`echo "deb [signed-by=/etc/apt/keyrings/vendor.gpg] https://vendor.example/apt stable main" \| sudo tee /etc/apt/sources.list.d/vendor.list`<br>`sudo apt update`<br><sub>copy the exact lines from the vendor's docs; signed-by ties the key to this one repository</sub> | `sudo rpm --import https://vendor.example/key.asc`<br>`sudo dnf config-manager --add-repo https://vendor.example/vendor.repo`<br><sub>Fedora 41+: dnf config-manager addrepo --from-repofile=URL</sub> |
| Community repositories | `sudo add-apt-repository ppa:owner/name`<br><sub>Ubuntu PPAs are run by third parties: check who maintains one first</sub> | `sudo dnf copr enable owner/project`<br><sub>Fedora Copr is third-party too: same caution</sub> |
| Extra packages for RHEL (EPEL) | *not needed* | `sudo dnf install epel-release`<br><sub>Rocky and AlmaLinux; on RHEL follow the EPEL docs</sub> |

**Other ways to install (Snap, Flatpak, scripts, source)**

| Action | Debian / Ubuntu (apt) | RHEL / Fedora (dnf) |
| --- | --- | --- |
| Install a Snap app | `sudo snap install vlc`<br><sub>built into Ubuntu</sub> | `sudo dnf install snapd`<br>`sudo snap install vlc`<br><sub>install snapd first; RHEL needs EPEL for it</sub> |
| Install a Flatpak app | `sudo apt install flatpak`<br>`flatpak install flathub org.videolan.VLC`<br><sub>add the Flathub repository first (flathub.org/setup)</sub> | `flatpak install flathub org.videolan.VLC`<br><sub>built into Fedora; on RHEL install flatpak first</sub> |
| Update Snap and Flatpak apps | `sudo snap refresh`<br>`flatpak update`<br><sub>snaps also update themselves in the background</sub> | `sudo snap refresh`<br>`flatpak update` |
| Run a vendor's install script | `curl -fsSLO https://vendor.example/install.sh`<br>`less install.sh`<br>`sudo sh install.sh`<br><sub>download, read, then run: never curl ... \| sudo sh</sub> | `curl -fsSLO https://vendor.example/install.sh`<br>`less install.sh`<br>`sudo sh install.sh`<br><sub>download, read, then run: never curl ... \| sudo sh</sub> |
| Python tools, without sudo pip | `sudo apt install pipx`<br>`pipx install httpie`<br><sub>each tool gets its own environment</sub> | `sudo dnf install pipx`<br>`pipx install httpie`<br><sub>each tool gets its own environment</sub> |
| Build from source (last resort) | `./configure && make`<br>`sudo make install`<br><sub>installs into /usr/local; the package manager can't update or remove it</sub> | `./configure && make`<br>`sudo make install`<br><sub>installs into /usr/local; the package manager can't update or remove it</sub> |

> **Official documentation**
> - Debian and Ubuntu: [Ubuntu package management](https://documentation.ubuntu.com/server/how-to/software/package-management/), [Ubuntu automatic updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/), [Debian package management](https://www.debian.org/doc/manuals/debian-reference/ch02.en.html), [apt](https://manpages.debian.org/stable/apt/apt.8.en.html), [apt-mark](https://manpages.debian.org/stable/apt/apt-mark.8.en.html), [dpkg](https://manpages.debian.org/stable/dpkg/dpkg.1.en.html), [adding third-party repositories safely](https://wiki.debian.org/DebianRepository/UseThirdParty)
> - RHEL and Fedora: [managing software with DNF (RHEL 9)](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool/index), [DNF command reference](https://dnf.readthedocs.io/en/latest/command_ref.html), [DNF5 (Fedora 41+)](https://dnf5.readthedocs.io/en/latest/), [DNF Automatic](https://dnf.readthedocs.io/en/latest/automatic.html), [Fedora DNF guide](https://docs.fedoraproject.org/en-US/quick-docs/dnf/), [EPEL](https://docs.fedoraproject.org/en-US/epel/), [RPM](https://rpm.org/documentation.html)
> - Other formats: [Snap](https://snapcraft.io/docs), [Flatpak](https://docs.flatpak.org/en/latest/using-flatpak.html), [Flathub setup](https://flathub.org/setup), [pipx](https://pipx.pypa.io/stable/), [why pip install is blocked system-wide](https://packaging.python.org/en/latest/specifications/externally-managed-environments/)

> **Signals for kill**
>
> 15 TERM → ask nicely (the default)  
> 9 KILL → force, no cleanup  
> 1 HUP → reload config, for many daemons

> **Root access**
>
> sudo command → run one command as root  
> sudo !! → re-run the last command as root  
> sudo -i → root shell (exit to leave)

---

## Part 3: Network troubleshooting

*Connectivity, IP configuration, DNS, ports, the ip command, dig, and finding a host from an IP or MAC. Many of these need sudo.*

### 15. Network troubleshooting

> **Work bottom-up** — test each layer before moving to the next:
> 1. `ping -c 4 127.0.0.1` checks the local network stack
> 2. `ip a` and `ip r` check for a valid IP and default gateway
> 3. Ping the gateway
> 4. `ping -c 4 8.8.8.8` checks the internet without DNS
> 5. Ping a hostname to test DNS
> 6. Test the service port
> 7. `traceroute` or `mtr` shows where the path dies

**Reachability**

| Action | Command | More options |
| --- | --- | --- |
| Ping | `ping -c 4 host`<br><sub>Linux pings forever without -c</sub> | `ping -c 4 -M do -s 1472 host`<br><sub>tests the path MTU</sub> |
| Trace the route | `traceroute host` | `mtr host`<br><sub>live traceroute with packet loss per hop</sub> |
| Test a TCP port | `nc -zv host 443` | `timeout 3 bash -c '</dev/tcp/host/443' && echo open` |
| Test a website | `curl -I https://site` | `curl -v https://site`<br><sub>full request, TLS and headers</sub> |

**IP configuration**

| Action | Command | More options |
| --- | --- | --- |
| Show IP addresses | `ip a` | `hostname -I`<br><sub>just the IPs</sub> |
| Default gateway and routes | `ip r` | `ip route get 8.8.8.8`<br><sub>which interface and gateway a packet would use</sub> |
| Interface status | `ip -br link` | `nmcli device status` |
| Renew DHCP lease | `sudo dhclient -r`<br>`sudo dhclient` | `sudo nmcli con up "Wired connection 1"`<br><sub>NetworkManager; list names with nmcli con show</sub> |
| Wi-Fi networks and signal | `nmcli dev wifi list` | `iw dev wlan0 link` |

**DNS**

| Action | Command | More options |
| --- | --- | --- |
| Look up a name | `dig +short host` | `host host`<br>`nslookup host` |
| Ask a specific DNS server | `dig @8.8.8.8 host` |   |
| Look up a record type | `dig domain MX` | `dig domain TXT +short` |
| DNS servers in use | `resolvectl status` | `cat /etc/resolv.conf` |
| Flush the DNS cache | `sudo resolvectl flush-caches` |   |
| Resolve like apps do (hosts file + DNS) | `getent hosts host` | `cat /etc/hosts`<br><sub>local overrides</sub> |

**Connections and ports**

| Action | Command | More options |
| --- | --- | --- |
| All connections with process | `sudo ss -tunap` | `netstat -tunap`<br><sub>older net-tools</sub> |
| What is listening | `sudo ss -tulpn` |   |
| Who owns port 443 | `sudo ss -ltnp 'sport = :443'` | `sudo lsof -i :443` |
| Established connections only | `ss -tn state established` |   |

**Fixes and capture (run as root)**

| Action | Command | More options |
| --- | --- | --- |
| Bounce an interface | `sudo ip link set eth0 down`<br>`sudo ip link set eth0 up` |   |
| Restart networking | `sudo systemctl restart NetworkManager` | `sudo systemctl restart systemd-networkd`<br><sub>servers without NetworkManager</sub> |
| Check proxy settings | `env \| grep -i proxy` |   |
| Firewall status | `sudo ufw status verbose`<br><sub>Ubuntu</sub> | `sudo firewall-cmd --list-all`<br><sub>RHEL/Fedora</sub> |
| Packet capture | `sudo tcpdump -i eth0 port 443` | `sudo tcpdump -i eth0 -w cap.pcap`<br><sub>open the file in Wireshark</sub> |

### 16. The ip command and older equivalents

> **ip replaces ifconfig, route and arp** — net-tools is deprecated and missing from many new installs. Changes made with ip are lost on reboot; make them permanent with nmcli, netplan (Ubuntu) or your distro's network config files.

**Look at interfaces**

| Action | ip (modern) | net-tools (older) |
| --- | --- | --- |
| List all interfaces | `ip link` | `ifconfig -a` |
| Brief one-line view | `ip -br a` | *not built in* |
| One interface | `ip a show eth0` | `ifconfig eth0` |
| Only interfaces that are up | `ip link show up` | `ifconfig` |
| MAC addresses | `ip -br link` | `ifconfig -a \| grep ether` |
| Colour output | `ip -c a` | *not built in* |

**Statistics and settings**

| Action | ip (modern) | net-tools (older) |
| --- | --- | --- |
| Packet and error counters | `ip -s link show eth0` | `netstat -i` |
| Link speed and duplex | `sudo ethtool eth0`<br><sub>separate ethtool package</sub> | *not built in* |
| Driver name and version | `ethtool -i eth0` | *not built in* |
| Routing table | `ip route` | `route -n` |
| ARP (neighbour) table | `ip neigh` | `arp -n` |

**Change an interface (run as root; lost on reboot)**

| Action | ip (modern) | net-tools (older) |
| --- | --- | --- |
| Bring an interface up or down | `sudo ip link set eth0 up`<br>`sudo ip link set eth0 down` | `sudo ifconfig eth0 up` |
| Add an IP address | `sudo ip addr add 192.168.1.50/24 dev eth0` | `sudo ifconfig eth0 192.168.1.50 netmask 255.255.255.0` |
| Remove an IP address | `sudo ip addr del 192.168.1.50/24 dev eth0` | *not built in* |
| Set the default gateway | `sudo ip route add default via 192.168.1.1` | `sudo route add default gw 192.168.1.1` |
| Change the MTU | `sudo ip link set eth0 mtu 9000` | `sudo ifconfig eth0 mtu 9000` |
| Clear the ARP table | `sudo ip neigh flush all` | `sudo arp -d 192.168.1.50` |

### 17. dig options

> **dig is the standard DNS tool on Linux** — install it with `sudo apt install dnsutils` or `sudo dnf install bind-utils`. `nslookup` is in the same package and works just like it does on Windows.

**Everyday lookups**

| Action | dig | host / nslookup |
| --- | --- | --- |
| Basic lookup | `dig example.com` | `host example.com` |
| Just the answer | `dig +short example.com` |   |
| Answer section only | `dig +noall +answer example.com` |   |
| Ask a specific server | `dig @1.1.1.1 example.com` | `nslookup example.com 1.1.1.1` |
| Reverse lookup (IP to name) | `dig -x 192.168.1.50` | `host 192.168.1.50` |

**Record types**

| Action | dig | host / nslookup |
| --- | --- | --- |
| Mail servers | `dig example.com MX` | `host -t MX example.com` |
| Name servers | `dig example.com NS` | `host -t NS example.com` |
| Text records (SPF, verification) | `dig example.com TXT` | `host -t TXT example.com` |
| Start of authority | `dig example.com SOA` | `host -t SOA example.com` |

**Deeper troubleshooting**

| Action | dig | host / nslookup |
| --- | --- | --- |
| Trace delegation from the root servers | `dig +trace example.com` | *not built in* |
| Use TCP instead of UDP | `dig +tcp example.com` |   |
| Timeout and retries | `dig +time=5 +tries=2 example.com` | `nslookup -timeout=5 -retry=2 example.com` |
| Zone transfer (list the whole zone) | `dig AXFR example.com @ns1.example.com`<br><sub>usually refused unless the server allows transfers</sub> | `host -l example.com ns1.example.com` |

### 18. Hostname from an IP or MAC address

> **When a lookup comes back empty**
> - ARP only sees the local subnet. From another subnet you get your router's MAC, not the device's, so use the DHCP lease or the router or firewall's lease table.
> - Linux writes MAC addresses in lowercase with colons, as in aa:bb:cc:dd:ee:ff. Use grep -i so case doesn't matter.
> - Reverse DNS returns nothing if the device has no PTR record, and nmblookup returns nothing if NetBIOS is disabled or blocked. When both fail, the DHCP lease is usually the best source.

**IP address to hostname**

| Action | Command | More options |
| --- | --- | --- |
| Reverse DNS lookup | `dig -x 192.168.1.50 +short` | `host 192.168.1.50` |
| Resolve using the OS resolver | `getent hosts 192.168.1.50` |   |
| NetBIOS name (Windows hosts) | `nmblookup -A 192.168.1.50`<br><sub>samba tools; needs UDP 137 open</sub> |   |
| mDNS name (printers, Macs, IoT) | `avahi-resolve -a 192.168.1.50`<br><sub>avahi-utils package</sub> |   |
| This machine's own name | `hostname` | `hostnamectl` |

**MAC address to hostname (find the IP first, then resolve it)**

| Action | Command | More options |
| --- | --- | --- |
| 1. Fill the ARP table | `ping -c 1 192.168.1.50` | `sudo nmap -sn 192.168.1.0/24`<br><sub>sweeps the whole subnet</sub> |
| 2. Find the IP for a MAC | `ip neigh \| grep -i "aa:bb:cc:dd:ee:ff"` | `arp -n \| grep -i "aa:bb:cc:dd:ee:ff"` |
| 3. Turn that IP into a name | `dig -x <ip> +short` | `host <ip>` |
| All three steps in one line | `ip neigh \| grep -i "aa:bb:cc:dd:ee:ff" \| awk '{print $1}' \| xargs -r -n1 host` |   |
| Scan the subnet for MACs and names | `sudo nmap -sn 192.168.1.0/24`<br><sub>MACs only appear when run as root on the same subnet</sub> |   |

> **Old command → new command**
>
> ifconfig → ip a  
> route → ip r  
> arp → ip neigh  
> netstat → ss  
> nslookup → dig

> **Install the network tools**
>
> `sudo apt install dnsutils traceroute mtr-tiny nmap tcpdump`  
>   
> `sudo dnf install bind-utils traceroute mtr nmap tcpdump`
