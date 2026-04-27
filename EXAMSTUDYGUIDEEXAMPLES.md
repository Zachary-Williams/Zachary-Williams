🚀 CEG 2350 — EVERYTHING WITH EXAMPLES
🖥️ Shells
Shell Types
bash (Linux/Mac)
Example: echo "Hello from bash"

zsh (Mac)
Example: ls **/*.txt

sh (POSIX shell)
Example: sh script.sh

PowerShell  
Example: Get-ChildItem

cmd.exe  
Example: dir

🔐 SSH
Basic SSH
ssh zach@192.168.1.10

Private Key
Location: ~/.ssh/id_ed25519

Permissions:
chmod 600 ~/.ssh/id_ed25519

Public Key → authorized_keys
Public key: id_ed25519.pub

Append to server:
cat id_ed25519.pub >> ~/.ssh/authorized_keys

📁 Files, Directories, OS Structure
Linux Filesystem
/etc/passwd

/home/zach/

/var/log/syslog

Commands
ls -l

cp file1 file2

mkdir newdir

rmdir emptydir

mv old new

rm file.txt

cd /etc

cat notes.txt

touch empty.txt

head -5 file.txt

less bigfile.log

File Extensions
script.sh (shell script)

notes.txt (text file)

program.py (Python)

🔐 Ownership & Permissions
rwx Example
-rwxr-x--- 1 zach staff 4096 test.sh

user: rwx

group: r-x

other: ---

chmod
chmod 755 script.sh

chown
chown zach:staff file.txt

adduser
sudo adduser alice

📝 Scripting
Environment Variables
$HOME → /home/zach

$USER → zach

$PATH → /usr/bin:/bin:/usr/local/bin

Aliases
alias ll='ls -la'

diff
diff file1.txt file2.txt

find
find /var -name "*.log"

wc
wc -l file.txt

sort + uniq
sort names.txt | uniq

which
which python3

🔄 IO Streams
Redirection
Input: command < input.txt

Output: command > out.txt

Append: command >> out.txt

Pipe: ls | grep ".txt"

Tee: ls | tee files.txt

🧑‍💻 Running Scripts
source
source env.sh

interpreter
bash script.sh

shebang
./script.sh  
Inside file: #!/bin/bash

PATH execution
Add to PATH:
export PATH=$PATH:/home/zach/scripts

🧪 Bash Scripting Examples
Variables
name="Zach"

Input
read username

printf
printf "User: %s\n" "$USER"

Arguments
echo "First arg: $1"

if
bash
if [ $x -gt 10 ]; then
  echo "Big"
fi
for
bash
for f in *.txt; do
  echo $f
done
while
bash
while true; do
  echo "loop"
done
case
bash
case $1 in
  start) echo "Starting";;
  stop) echo "Stopping";;
esac
getopts
while getopts "ab:" opt; do ... done

function
bash
hello() {
  echo "Hello $1"
}
🔍 Regex Tools
grep
grep "error" logfile

sed
sed 's/foo/bar/g' file.txt

awk
awk '{print $1, $3}' data.txt

🧩 Computer Hardware
Examples
CPU → Intel i7

RAM → 16GB DDR4

Disk → 1TB NVMe SSD

GPU → NVIDIA RTX 3060

Motherboard → ASUS Prime

🖥️ VMs
Hypervisor
VirtualBox

VMware

Host considerations
Give VM 4GB RAM, 2 CPUs

Installing guest
Boot ISO → install Ubuntu

🔄 Boot Process
BIOS/UEFI loads firmware

POST checks RAM

Bootloader (GRUB)

Kernel loads drivers

OS starts services

💾 Filesystems & Disks
Block Devices
/dev/sda (HDD/SSD)

/dev/nvme0n1 (NVMe)

Character Devices
/dev/null

/dev/zero

Partition Tables
MBR example: 4 primary partitions

GPT example: /dev/sda1, /dev/sda2, /dev/sda3

Tools
fdisk /dev/sda

gdisk /dev/nvme0n1

parted

Filesystems
Windows → NTFS

Linux → ext4

Mac → APFS

Inode Example
stat file.txt shows inode number.

Links
Hard link: ln file1 file2

Symlink: ln -s file1 linkname

du / df
du -sh /var/log

df -h

mkfs
mkfs.ext4 /dev/sdb1

mount
mount /dev/sdb1 /mnt

fstab entry
/dev/sdb1 /mnt ext4 defaults 0 2

📦 Compression
tar
tar -czvf backup.tar.gz /home/zach

⚙️ Process Control
ps
ps aux | grep ssh

top
Shows CPU/memory usage.

kill
kill 1234  
kill -9 1234

jobs
jobs  
bg %1  
fg %1

systemctl
systemctl start ssh

systemctl enable nginx

systemctl status apache2

journalctl
journalctl -u ssh

🧑‍💻 Programming
Interpreted
python3 script.py

Compiled
gcc main.c -o main

Compilation Stages
Preprocessor: #include <stdio.h>

Compiler: turns C → assembly

Assembler: assembly → machine code

Linker: links libraries

ELF Example
file /bin/ls → “ELF 64-bit executable”

Makefile
make
main: main.o util.o
    gcc main.o util.o -o main
🌐 Networking
NIC Example
ip link show

IPv4
192.168.1.10/24

DNS
nslookup google.com

DHCP
Automatic IP assignment.

NAT
Home router translating private → public IP.

Ports
HTTP: 80

HTTPS: 443

SSH: 22

Commands
ping 8.8.8.8

curl http://example.com

wget file.txt

hostname

ip a

route -n

nslookup example.com

traceroute
traceroute google.com

tcpdump
tcpdump -i eth0

🔐 SSH Protocol
ssh
ssh user@server

ssh-keygen
ssh-keygen -t ed25519

scp
scp file.txt user@server:/tmp

sftp
sftp user@server

known_hosts
Stores server fingerprints.

🔧 Git
clone
git clone git@github.com:user/repo.git

add
git add file.txt

commit
git commit -m "message"

push
git push

pull
git pull

branch
git branch new-feature

checkout
git checkout new-feature

merge
git merge main

.gitignore
Example:

Code
*.log
*.tmp
node_modules/
