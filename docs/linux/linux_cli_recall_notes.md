# Linux CLI Recall Notes

The Linux command-line interface (CLI) centers on navigating the Filesystem Hierarchy Standard, chaining small utilities via standard streams, and managing system processes and permissions.

## 1. Filesystem Hierarchy & Navigation

Linux organizes all files and devices under a single root directory (`/`).

| Directory | Purpose |
| :--- | :--- |
| **`/`** | Root of the entire filesystem tree. |
| **`/bin` & `/usr/bin`** | Essential user command binaries (`ls`, `cp`, `grep`). |
| **`/sbin` & `/usr/sbin`** | System administration binaries (`ip`, `fdisk`, `reboot`). |
| **`/etc`** | Host-specific system configuration files (`fstab`, `passwd`, `ssh/`). |
| **`/home`** | Personal directories for standard users (`~` expands to `$HOME`). |
| **`/var`** | Variable data files: logs (`/var/log`), mail, spools, and caches. |
| **`/tmp`** | Temporary files; usually cleared on reboot. |
| **`/dev`** | Device files representing hardware (`/dev/sda`, `/dev/null`). |
| **`/proc` & `/sys`** | Virtual filesystems exposing kernel and process state in real time. |

*   **Navigation & Inspection:** `pwd` (print working directory), `cd -` (switch to previous directory), `ls -la` (long format including hidden `.` files), `tree -L 2` (visual directory tree to depth 2).
*   **Manipulation:** `mkdir -p a/b/c` (create nested directories), `cp -r` (recursive copy), `mv` (move or rename), `rm -rf` (recursive forced deletion—irreversible), `ln -s target link` (create symbolic link).
*   **Search:**
    *   `find /var/log -name "*.log" -mtime -7` — locate files by name, type (`-type f`), size, or modification time.
    *   `which <cmd>` / `type <cmd>` — locate executable path or identify shell built-ins and aliases.

---

## 2. Standard Streams, Redirection & Pipes

Every Linux process opens three file descriptors by default: **0 (`stdin`)**, **1 (`stdout`)**, and **2 (`stderr`)**.

*   **Output Redirection:** `cmd > file` (overwrite `stdout`), `cmd >> file` (append `stdout`), `cmd 2> err.log` (redirect `stderr`), `cmd &> all.log` or `cmd > out.log 2>&1` (combine both streams).
*   **Input & Null Sink:** `cmd < input.txt` feeds a file to `stdin`; `cmd 2>/dev/null` discards error output.
*   **Piping (`|`):** Connects `stdout` of the left command directly to `stdin` of the right command (`cat access.log | grep 404 | wc -l`).
*   **Stream Splitting & Argument Building:**
    *   `tee`: Writes `stdin` to both `stdout` and a file simultaneously (`echo "val" | sudo tee /etc/conf`).
    *   `xargs`: Converts lines from `stdin` into command-line arguments (`find . -name "*.tmp" | xargs rm`).

---

## 3. Text Processing & Filtering

*   **Viewing:** `cat` (concatenate), `less` (paginated viewer; `/` to search, `q` to quit), `head -n 20` / `tail -f` (first N lines / follow live log growth).
*   **Searching (`grep`):**
    *   `grep -rn "pattern" /path` — recursive search with line numbers.
    *   `grep -iE "err|warn" file` — case-insensitive extended regex match.
    *   `grep -v "exclude"` — invert match (exclude lines).
*   **Column & Stream Editing:**
    *   `cut -d':' -f1 /etc/passwd` — extract the 1st field delimited by `:`.
    *   `awk '{print $1, $NF}' file` — print first and last whitespace-separated columns; supports pattern-action rules (`awk '$3 > 500 {sum += $3} END {print sum}'`).
    *   `sed -i 's/old/new/g' file` — in-place global regex substitution.
*   **Sorting & Deduplication:** `sort -n` (numeric sort), `sort -u` or `sort | uniq -c` (count unique occurrences; `uniq` requires sorted input), `wc -l` (line count).

---

## 4. Permissions, Ownership & Users

File modes consist of three permission sets—**User (owner)**, **Group**, and **Others**—each combining **Read (`r` = 4)**, **Write (`w` = 2)**, and **Execute (`x` = 1)**.

| Octal | Symbolic | Meaning |
| :--- | :--- | :--- |
| **`755`** | `rwxr-xr-x` | Owner has full control; group and others can read and execute (standard for scripts/directories). |
| **`644`** | `rw-r--r--` | Owner can read/write; group and others can only read (standard for regular files). |
| **`600`** | `rw-------` | Only owner can read/write (required for SSH private keys). |

*   **Commands:** `chmod 755 script.sh` or `chmod +x script.sh`; `chown -R user:group /dir` (recursive ownership change); `umask` (sets default permission mask for new files).
*   **Special Bits:** `SUID` (`4xxx`, runs with owner's privileges), `SGID` (`2xxx`, inherits directory group), `Sticky Bit` (`1xxx`, restricts deletion in shared folders like `/tmp` to file owners).
*   **Privilege Elevation:** `sudo <cmd>` (execute as root per `/etc/sudoers`), `su - username` (switch user with full login environment).

---

## 5. Process, Job & Service Management

*   **Inspection:** `ps aux` (snapshot of all running processes), `top` / `htop` (real-time CPU/memory monitor), `pgrep -f name` (find PID by pattern).
*   **Signals & Termination:** `kill -15 <PID>` (`SIGTERM`, graceful shutdown—default), `kill -9 <PID>` (`SIGKILL`, immediate kernel termination), `pkill -f name`.
*   **Job Control:** Append `&` to run in background; `Ctrl+Z` suspends foreground job; `jobs` lists shell jobs; `bg %1` resumes in background; `fg %1` brings to foreground; `nohup cmd &` detaches process from terminal hangup (`SIGHUP`).
*   **Systemd Services:** `systemctl status|start|stop|restart|enable <service>` and `journalctl -u <service> -f` (follow service logs).

---

## 6. Networking, Archives & Shell Productivity

*   **Networking:**
    *   `ip a` / `ip r` — inspect network interfaces and routing table.
    *   `ss -tulnp` — list listening TCP/UDP ports and owning processes.
    *   `curl -I <url>` / `wget <url>` — inspect HTTP headers or download files.
    *   `ssh user@host` / `scp local.file user@host:/remote/path` — remote shell and secure copy.
*   **Compression & Archives:**
    *   Create `.tar.gz`: `tar -czvf archive.tar.gz /dir`
    *   Extract `.tar.gz`: `tar -xzvf archive.tar.gz -C /target`
*   **Disk & Memory:** `df -h` (filesystem disk usage), `du -sh *` (directory sizes), `free -h` (RAM and swap usage).
*   **Shell Shortcuts & Chaining:**
    *   `cmd1 && cmd2` (run `cmd2` only if `cmd1` exits `0`), `cmd1 || cmd2` (run `cmd2` if `cmd1` fails), `cmd1 ; cmd2` (run sequentially regardless).
    *   `!!` (repeat last command; `sudo !!` reruns with root), `!$` (last argument of previous command), `Ctrl+R` (reverse-search command history), `Ctrl+C` (send `SIGINT`), `Ctrl+D` (send `EOF` / exit shell).