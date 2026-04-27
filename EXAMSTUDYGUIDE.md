🖥️ Intro Topics & Shells
Shells
Windows: PowerShell, CMD

Linux/Mac: bash, sh, zsh

Shell = command interpreter.

SSH
ssh user@host

Private key: ~/.ssh/id_rsa or id_ed25519

Permissions: 600

Public key: id_rsa.pub → goes into ~/.ssh/authorized_keys

📁 Files, Directories, OS Structure
Filesystem Layout (Linux/Mac)
/ root

/home users

/etc configs

/bin, /usr/bin executables

/var logs

/dev devices

/mnt mount points

Commands
ls, cp, mv, rm, mkdir, rmdir, cd

cat, head, tail, less, more

touch (create empty file)

vim (editor)

File Extensions
Meaningful to humans, not required by OS.

🔐 Ownership & Permissions
Three classes: user, group, other

Permissions: r (4), w (2), x (1)

Change permissions: chmod 755 file

Change owner: chown user file

Change group: chgrp group file

Create users/groups: adduser, deluser

sudo = run as root

📝 Scripting
Environment Variables
$HOME, $USER, $SHELL, $PATH

Customization Files
~/.bashrc, ~/.profile

Useful Commands
diff, find, file, wc, sort, uniq, whereis, which

IO Streams
stdin <

stdout >

append >>

stderr 2>

pipe |

tee writes to file and screen

Running Scripts
source script.sh (current shell)

bash script.sh

./script.sh (requires #!/bin/bash + executable bit)

Add directory to PATH to run by name.

Bash Scripting Basics
Variables: x=5

Input: read var

Output: echo, printf

Arguments: $1, $2, $@

Conditionals: if, test, [ ]

Loops: for, while

case

getopts for flags

Functions: myfunc() { ... }

Regex Tools
grep (search)

sed (search/replace)

awk (column-based processing)

🧩 Computer Hardware & VMs
Hardware
CPU: executes instructions

RAM: volatile memory

Disk: HDD/SSD/NVME

GPU: integrated vs discrete

Motherboard: connects components

VMs
Hypervisor (VirtualBox, VMware)

Host resources matter (RAM, CPU)

Install guest OS from ISO

🔄 Boot Process
BIOS/UEFI

POST

Bootloader (GRUB)

Kernel

OS init

💾 Filesystems & Disks
Device Types
Block: SSD, HDD, NVME, USB

Character: /dev/null, /dev/zero, /dev/random

Partition Tables
MBR (older, 4 partitions)

GPT (modern, many partitions)

Tools
fdisk, gdisk, parted

Filesystems
Windows: NTFS

Linux: ext4

Mac: APFS

Inodes
Store metadata + pointers to data blocks

Links
Hard link: another name for same inode

Symlink: pointer to another path

Tools
ln, stat, du, df, mkfs

Mounting
mount, umount

/etc/fstab for automount

Compression
tar, gzip

tar -czvf file.tar.gz dir/

⚙️ Process Control
Terms
Process = running program

Daemon = background service

States
Running

Sleeping

Stopped

Zombie

Orphan

Metadata
PID, PPID, user, command, TTY

Tools
ps, top, kill, jobs, bg, fg

Services
systemctl start/stop/restart/enable/disable

journalctl for logs

🧑‍💻 Programming
Interpreted
bash, python

Compiled
C/C++, Java

Java: JDK (compiler) vs JVM (runtime)

Compilation Steps
Preprocessor

Compiler

Assembler

Linker

Tools
gcc, g++, flags

ldd (shared libs)

Executables
Linux: ELF

Windows: EXE

Makefiles
target: dependencies

actions (tab‑indented)

🌐 Networking
Physical Layer
WiFi, Ethernet, Fiber

NIC
Has MAC address

Interfaces: eth0, wlan0, enp0s3

Concepts
IPv4 vs IPv6

DNS → name → IP

DHCP → auto IP

Subnets

Routes

NAT

Ports

Sockets

URL structure

IPv4 & CIDR
Example: 192.168.1.0/24

Applied questions: interpret command outputs

Firewalls
INPUT (ingress)

OUTPUT (egress)

AWS Security Groups = allow rules only

Commands
ip, ifconfig, route, ping, curl, wget, hostname, nslookup

Also: arp, iptables, nmap, traceroute, tcpdump

Protocols
HTTP

HTTPS (certificates + CAs)

SSH Tools
ssh, ssh-keygen, scp, sftp

Files: private key, public key, config, known_hosts, authorized_keys

🔧 Git
Concepts
Version control = track changes over time

Clone with SSH
Generate SSH key

Add public key to GitHub

git clone git@github.com:user/repo.git

Commands
git status

git add

git commit

git push

git pull

git branch

git checkout

git merge

Files
