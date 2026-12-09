# Linux Fundamentals — Cheat Sheet

Commands below are intended for a Linux learning VM such as Kali Linux. Examples use a practice directory and harmless test files.

## 1. Navigation and directory listing

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Print current working directory. | `pwd` |
| `ls` | List files and directories. | `ls` |
| `ls -l` | Long listing, including permissions and ownership. | `ls -l` |
| `ls -la` | Include hidden files. | `ls -la` |
| `cd DIR` | Change directory. | `cd Documents` |
| `cd ..` | Move to parent directory. | `cd ..` |
| `cd ~` | Move to home directory. | `cd ~` |

## 2. Create, copy, move and remove files

| Command | Purpose | Example |
|---|---|---|
| `mkdir NAME` | Create a directory. | `mkdir task1` |
| `touch FILE` | Create an empty file or update its timestamp. | `touch demo.txt` |
| `cp SOURCE DEST` | Copy a file. | `cp demo.txt copy.txt` |
| `mv SOURCE DEST` | Move or rename a file. | `mv copy.txt notes.txt` |
| `cat FILE` | Display file contents. | `cat notes.txt` |
| `less FILE` | View a file page by page. | `less notes.txt` |
| `nano FILE` | Edit a text file in Nano. | `nano notes.txt` |
| `rm FILE` | Remove a file. | `rm notes.txt` |
| `rmdir DIR` | Remove an empty directory. | `rmdir old-folder` |

Be careful with `rm`: deletion may be difficult to reverse. Check the path before running it. Avoid `rm -rf` unless you fully understand the target and consequences.

## 3. File permissions — chmod

Linux permissions are commonly represented by:
- `r` = read = 4
- `w` = write = 2
- `x` = execute = 1

The three permission digits represent **owner**, **group** and **others**, in that order.

| Mode | Meaning |
|---|---|
| `600` | Owner: read/write; group: none; others: none |
| `644` | Owner: read/write; group and others: read |
| `700` | Owner: read/write/execute; group and others: none |
| `755` | Owner: read/write/execute; group and others: read/execute |

### Example: set a private file permission
```bash
touch demo.txt
chmod 600 demo.txt
ls -l demo.txt
```

Expected permission string begins with:
```text
-rw-------
```

`chmod 600 demo.txt` means the owner can read and write the file. Group members and others have no permissions. It does not encrypt the file.

## 4. File ownership — chown

`chown` changes the owner and optionally the group of a file. It commonly requires administrator privileges.

```bash
ls -l demo.txt
sudo chown student demo.txt
sudo chown student:student demo.txt
```

The `student` account and group must exist for the relevant ownership change to succeed. Only use this on a practice VM and understand the account names before running it.

**Difference:** `chmod` changes permissions; `chown` changes ownership.

## 5. Package management — apt and dpkg

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh package lists. |
| `sudo apt upgrade` | Upgrade installed packages. |
| `sudo apt install PACKAGE` | Install a package. |
| `sudo apt remove PACKAGE` | Remove a package. |
| `apt search KEYWORD` | Search package names/descriptions. |
| `dpkg -l` | List packages known to dpkg. |
| `dpkg -l \| grep nmap` | Filter package list for Nmap. |
| `dpkg -s PACKAGE` | Show package status/details. |

Review package changes before confirming an installation or upgrade.

## 6. Networking commands

| Command | Purpose | Example |
|---|---|---|
| `ip addr` | Show network interfaces and IP addresses. | `ip addr` |
| `ip route` | Show routing table. | `ip route` |
| `ping -c 4 HOST` | Send four connectivity test packets. | `ping -c 4 127.0.0.1` |
| `ss -tuln` | Show listening TCP/UDP sockets. | `ss -tuln` |
| `traceroute HOST` | Display the network path toward a host. | `traceroute example.com` |
| `ifconfig` | Legacy interface display/configuration tool; may not be installed by default. | `ifconfig` |
| `netstat` | Legacy network statistics tool; may require `net-tools`. | `netstat -tuln` |

`127.0.0.1` is the loopback address of the local machine. Network tests against other devices should be limited to systems you own or are authorized to test.

## 7. Useful help commands

```bash
man chmod
chmod --help
ip --help
whoami
id
```

- `man COMMAND` opens the manual page.
- `whoami` prints the current username.
- `id` displays user and group IDs.

## 8. Practice sequence

Run these commands in your own Linux VM:

```bash
mkdir task1-practice
cd task1-practice
pwd
touch demo.txt
ls -l
chmod 600 demo.txt
ls -l demo.txt
ip addr
ping -c 4 127.0.0.1
```

Record the actual output or take screenshots for your internship evidence.
