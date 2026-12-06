# Linux Common & Advanced CLI Commands Reference

A comprehensive reference guide categorizing essential everyday Linux commands alongside advanced administrative, networking, debugging, and text-processing utilities.

---

## 1. File & Directory Operations

### Common Commands
| Command | Description | Example |
| :--- | :--- | :--- |
| `ls` | Lists directory contents (`-l` long format, `-a` hidden files, `-h` human-readable sizes). | `ls -lah /var/log` |
| `cd` | Changes the current working directory (`-` returns to previous directory). | `cd /etc/nginx` |
| `pwd` | Prints the full path of the current working directory. | `pwd` |
| `mkdir` | Creates new directories (`-p` creates parent directories as needed). | `mkdir -p project/{src,bin,docs}` |
| `cp` | Copies files and directories (`-r` recursive, `-p` preserve attributes). | `cp -rp source/ backup/` |
| `mv` | Moves or renames files and directories. | `mv old_name.txt new_name.txt` |
| `rm` | Removes files or directories (`-r` recursive, `-f` force without prompt). | `rm -rf /tmp/build_cache` |
| `touch` | Creates an empty file or updates the access/modification timestamps of an existing file. | `touch app.log` |
| `ln` | Creates hard or symbolic (`-s`) links between files. | `ln -s /usr/local/bin/app /usr/bin/app` |

### Advanced Commands
| Command | Description | Example |
| :--- | :--- | :--- |
| `find` | Searches directory hierarchies with complex filters (size, time, permissions, exec). | `find /var -type f -size +50M -mtime -3` |
| `rsync` | Fast, incremental file transfer and synchronization (`-a` archive, `-v` verbose, `-z` compress). | `rsync -avz --delete src/ user@host:/dest/` |
| `chattr` / `lsattr` | Changes or lists extended file attributes on Linux filesystems (e.g., `+i` immutable). | `sudo chattr +i /etc/resolv.conf` |
| `stat` | Displays detailed file metadata (inode, size, block count, octal permissions, exact timestamps). | `stat /etc/passwd` |
| `tree` | Displays directory structures in a depth-indented visual tree (`-L` max depth, `-d` dirs only). | `tree -L 2 -d /opt` |

---

## 2. Text Viewing, Parsing & Stream Manipulation

### Common Commands
| Command | Description | Example |
| :--- | :--- | :--- |
| `cat` | Concatenates and prints file contents to standard output (`-n` numbers lines). | `cat -n config.yaml` |
| `less` | Interactive terminal pager for viewing large files forward and backward. | `less +G /var/log/syslog` |
| `head` / `tail` | Outputs the first or last $N$ lines of a file (`tail -f` follows live updates). | `tail -n 50 -f /var/log/auth.log` |
| `grep` | Searches for patterns in text (`-i` ignore case, `-r` recursive, `-E` extended regex). | `grep -rnE "ERROR|FATAL" /var/log/` |
| `wc` | Counts lines (`-l`), words (`-w`), and bytes/characters (`-c`) in input. | `wc -l access.log` |
| `sort` | Sorts lines of text files (`-n` numeric, `-r` reverse, `-k` by column/key). | `sort -nr -k 2 data.txt` |
| `uniq` | Reports or omits adjacent duplicate lines (`-c` prefixes lines with occurrence count). | `sort ips.txt \| uniq -c \| sort -nr` |

### Advanced Commands
| Command | Description | Example |
| :--- | :--- | :--- |
| `awk` | Pattern-scanning and column-processing programming language. | `awk -F':' '$3 >= 1000 {print $1, $6}' /etc/passwd` |
| `sed` | Stream editor for filtering and transforming text via regex (`-i` edits in-place). | `sed -i 's/^#PermitRootLogin.*/PermitRootLogin no/' sshd_config` |
| `cut` | Extracts specific sections/columns from each line (`-d` delimiter, `-f` fields). | `cut -d',' -f1,3 users.csv` |
| `jq` | Lightweight command-line JSON processor for slicing, filtering, and mapping JSON data. | `curl -s api.example.com/status \| jq '.services[] \| select(.up==false)'` |
| `xargs` | Builds and executes command lines from standard input (`-P` runs processes in parallel). | `find . -name "*.jpg" -print0 \| xargs -0 -P 4 optipng` |
| `tee` | Reads from `stdin` and writes simultaneously to `stdout` and one or more files (`-a` append). | `dmesg \| tee boot_diagnostics.log` |
| `diff` / `comm` | Compares files line-by-line (`diff -u` unified format) or compares sorted files (`comm`). | `diff -u prod.conf staging.conf` |

---

## 3. Process, Performance & System Monitoring

### Common Commands
| Command | Description | Example |
| :--- | :--- | :--- |
| `ps` | Reports a snapshot of current processes (`aux` shows all users and background daemons). | `ps aux \| grep python` |
| `top` | Displays a dynamic, real-time view of running processes, CPU, and memory usage. | `top -u www-data` |
| `kill` / `pkill` | Sends signals to processes by PID (`kill`) or by name (`pkill`). | `kill -15 4821` / `pkill -9 runaway_app` |
| `uptime` | Shows how long the system has been running, logged-in users, and 1/5/15-min load averages. | `uptime` |
| `free` | Displays total, used, free, buffer/cache, and swap memory (`-h` human-readable). | `free -h` |
| `df` / `du` | Reports filesystem disk space usage (`df`) and estimates file/directory space usage (`du`). | `df -hT` / `du -sh /var/log/*` |
| `uname` | Prints system and kernel information (`-a` all info, `-r` kernel release). | `uname -a` |

### Advanced Commands
| Command | Description | Example |
| :--- | :--- | :--- |
| `htop` / `btop` | Interactive, visually enhanced system monitors with tree views and mouse/key controls. | `htop -t` |
| `lsof` | Lists open files and the processes holding them open (crucial for finding locked files/ports). | `lsof -i :8080` / `lsof +D /mnt/usb` |
| `strace` | Traces system calls and signals made/received by a process for low-level debugging. | `strace -f -e trace=openat,read ./app` |
| `vmstat` / `iostat` | Reports virtual memory statistics and CPU/disk I/O throughput metrics. | `vmstat 1 5` / `iostat -xz 1` |
| `nice` / `renice` | Launches or alters the scheduling priority (`-20` highest to `19` lowest) of a process. | `nice -n 10 ./heavy_backup.sh` |
| `nohup` / `tmux` | Runs commands immune to hangups (`nohup`) or manages persistent terminal sessions (`tmux`). | `nohup ./worker.py > worker.log 2>&1 &` |
| `sysctl` | Configures and reads kernel parameters at runtime (`-a` lists all, `-w` writes). | `sudo sysctl -w net.ipv4.ip_forward=1` |

---

## 4. Networking & Remote Connectivity

### Common Commands
| Command | Description | Example |
| :--- | :--- | :--- |
| `ip` | Modern utility for showing/manipulating routing, network devices, and interfaces. | `ip -br a` / `ip route show` |
| `ping` | Tests network reachability and round-trip latency using ICMP echo requests (`-c` count). | `ping -c 4 1.1.1.1` |
| `curl` | Transfers data from or to a server supporting HTTP, HTTPS, FTP, and more. | `curl -sL -w "%{http_code}\n" https://example.com -o /dev/null` |
| `wget` | Non-interactive network downloader (`-c` resume broken downloads, `-r` recursive). | `wget -c https://example.com/iso/linux.iso` |
| `ssh` | Connects securely to remote machines (`-i` identity key, `-L` local port forwarding). | `ssh -i ~/.ssh/id_ed25519 admin@192.168.1.50` |
| `scp` | Securely copies files between hosts over SSH (`-r` recursive, `-P` custom port). | `scp -r ./dist admin@192.168.1.50:/var/www/html` |

### Advanced Commands
| Command | Description | Example |
| :--- | :--- | :--- |
| `ss` | Socket statistics utility replacing `netstat` (`-t` TCP, `-u` UDP, `-l` listening, `-n` numeric, `-p` PID). | `ss -tulnp` |
| `dig` / `nslookup` | Queries DNS name servers for record resolution (`A`, `MX`, `TXT`, `+short`, `+trace`). | `dig +short example.com MX` |
| `tcpdump` | Command-line packet analyzer for capturing and inspecting raw network traffic. | `sudo tcpdump -i eth0 port 443 -w capture.pcap` |
| `mtr` | Combines `ping` and `traceroute` into a continuous real-time network path diagnostic tool. | `mtr -rwc 20 example.com` |
| `nc` (Netcat) | Reads and writes data across TCP/UDP connections (port scanning, banner grabbing, raw sockets). | `nc -zv 192.168.1.10 22 80 443` |
| `iptables` / `nft` | Configures Linux kernel netfilter firewall rules and NAT tables. | `sudo nft list ruleset` |

---

## 5. Users, Permissions & Services Administration

### Common Commands
| Command | Description | Example |
| :--- | :--- | :--- |
| `chmod` | Modifies file/directory access permissions via octal or symbolic notation. | `chmod 600 ~/.ssh/id_ed25519` |
| `chown` | Changes file owner and/or group (`-R` recursive). | `sudo chown -R www-data:www-data /var/www` |
| `sudo` | Executes a command as another user (typically `root`) according to security policy. | `sudo apt update && sudo apt upgrade -y` |
| `passwd` | Changes a user's password or manages password expiry (`-l` lock, `-u` unlock). | `sudo passwd deploy_user` |
| `systemctl` | Controls the `systemd` system and service manager. | `sudo systemctl restart nginx && systemctl status nginx` |
| `journalctl` | Queries and displays logs collected by `systemd-journald` (`-u` unit, `-xe` errors, `-f` follow). | `journalctl -u sshd --since "1 hour ago"` |

### Advanced Commands
| Command | Description | Example |
| :--- | :--- | :--- |
| `useradd` / `usermod` | Creates or modifies user accounts (`-aG` appends user to supplementary groups). | `sudo usermod -aG docker,sudo alice` |
| `visudo` | Safely edits `/etc/sudoers` with syntax validation to prevent lockout. | `sudo visudo` |
| `getfacl` / `setfacl` | Reads or sets fine-grained POSIX Access Control Lists beyond standard UGO permissions. | `setfacl -m u:bob:rw /shared/report.xlsx` |
| `crontab` | Manages scheduled user cron jobs (`-e` edit, `-l` list). | `crontab -l` |
| `lsblk` / `fdisk` | Lists block devices (`lsblk`) or partitions disks (`fdisk`, `parted`). | `lsblk -f` |
| `mount` / `umount` | Attaches or detaches filesystems and storage devices to the directory tree. | `sudo mount -o ro /dev/sdb1 /mnt/recovery` |

---

## 6. Archives, Compression & Checksums

### Common & Advanced Commands
| Command | Description | Example |
| :--- | :--- | :--- |
| `tar` | Archives multiple files into a tarball and optionally compresses (`-z` gzip, `-J` xz, `--zstd`). | `tar --zstd -cvf backup.tar.zst /etc/` |
| `gzip` / `zstd` | Compresses or decompresses single files (`zstd` offers much higher speed and compression ratios). | `zstd -d archive.tar.zst` |
| `zip` / `unzip` | Packages and extracts cross-platform `.zip` archives (`-r` recursive, `-l` list contents). | `unzip -q release.zip -d /opt/app` |
| `sha256sum` | Computes and verifies SHA-256 cryptographic message digests for file integrity. | `sha256sum -c checksums.txt` |
| `dd` | Low-level block-by-block copying and conversion (disk imaging, bootable USB creation). | `sudo dd if=ubuntu.iso of=/dev/sdX bs=4M status=progress` |