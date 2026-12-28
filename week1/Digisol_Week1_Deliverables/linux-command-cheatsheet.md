# Week 1 Linux Command Cheat Sheet

These are the Linux commands covered during the first-week practice. Examples are illustrative; use paths and usernames from your own environment.

## Navigation and files
| Command | Purpose |
|---|---|
| `pwd` | Show the current directory |
| `ls -la` | List files, including hidden files, with details |
| `cd /path` | Change directory |
| `mkdir -p folder/subfolder` | Create a directory path |
| `touch file.txt` | Create an empty file |
| `cp source destination` | Copy a file |
| `mv source destination` | Move or rename a file |
| `rm file.txt` | Remove a file |
| `rmdir folder` | Remove an empty directory |
| `cat file.txt` | Display a file |
| `less file.txt` | Read a file page by page |
| `grep 'text' file.txt` | Search for text |
| `find . -name '*.conf'` | Find matching files |

## Permissions, users and groups
| Command | Purpose |
|---|---|
| `chmod 640 file` | Set file permissions |
| `chown user:group file` | Change ownership |
| `whoami` | Show current username |
| `id` | Show user and group IDs |
| `groups` | Show group memberships |
| `sudo useradd username` | Create a user |
| `sudo usermod -aG group username` | Add a user to a supplementary group |

## Processes and services
| Command | Purpose |
|---|---|
| `ps aux` | List running processes |
| `top` | View live process activity |
| `pgrep -a process` | Find a process |
| `kill PID` | Send a termination signal |
| `systemctl status ssh` | Check SSH service status |
| `sudo systemctl start ssh` | Start SSH |
| `sudo systemctl enable ssh` | Enable SSH at startup |

## Packages and system information
| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh package information |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install tree -y` | Install tree |
| `tree --version` | Check tree version |
| `df -h` | Show disk usage |
| `free -h` | Show memory usage |
| `uname -a` | Show kernel and system information |

## Networking and SSH
| Command | Purpose |
|---|---|
| `ip a` | Show interfaces and IP addresses |
| `ip route` | Show routing table |
| `ping -c 4 example.com` | Test reachability |
| `ss -tulpn` | Show listening sockets |
| `ssh user@host` | Connect to a remote host |
| `ssh -i ~/.ssh/id_ed25519 ubuntu@PUBLIC_IP` | Connect to EC2 using a private key |

**Security reminder:** Never upload a private SSH key, password, AWS secret access key or session token to GitHub.
