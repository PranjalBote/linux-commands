# Linux Commands – All in One 🐧

---

## 1. Basic Commands

pwd        → show current directory  
ls         → list files  
ls -l      → detailed listing  
ls -a      → show hidden files  
cd         → change directory  
clear      → clear terminal  
whoami    → current user  
hostname  → system name  
date       → current date and time  
uptime    → system running time  

---

## 2. File & Directory Management

mkdir dir          → create directory  
rmdir dir          → delete empty directory  
touch file         → create empty file  
cp src dst         → copy file  
cp -r dir1 dir2    → copy directory  
mv src dst         → move/rename file  
rm file            → delete file  
rm -r dir          → delete directory  
rm -f file         → force delete  
find / -name file  → search file  
locate file        → quick file search  
tree               → directory structure  

---

## 3. File Viewing & Editing

cat file           → display file content  
less file          → view file page by page  
more file          → basic pager  
head file          → first 10 lines  
tail file          → last 10 lines  
tail -f file       → live log monitoring  
nano file          → edit using nano  
vi file            → edit using vi  

---

## 4. Permissions & Ownership

ls -l              → view permissions  
chmod 755 file     → change permissions  
chmod u+x file     → add execute permission  
chmod g-w file     → remove group write  
chown user file    → change owner  
chown user:group file → change owner & group  
umask              → default permission  

---

## 5. User & Group Management

who                → logged-in users  
w                  → active users  
id                 → user ID info  
last               → login history  
useradd username   → add user  
passwd username    → change password  
groupadd groupname → add group  

---

## 6. Process & System Monitoring

ps                 → running processes  
ps aux             → all processes  
top                → real-time monitoring  
htop               → enhanced monitoring  
kill PID           → terminate process  
kill -9 PID        → force kill  
nice                → set priority  
uptime             → system load  
uname -a           → system information  

---

## 7. Disk & Memory Management

df -h              → disk usage  
du -sh dir         → directory size  
lsblk              → block devices  
mount              → mount filesystem  
umount             → unmount filesystem  
fdisk -l           → partition table  
free -h            → memory usage  

---

## 8. Networking Commands

ip a               → network interfaces  
ip r               → routing table  
ping host          → test connectivity  
ss -tuln           → open ports  
netstat -tuln      → open ports (legacy)  
traceroute host    → network path  
nslookup domain    → DNS lookup  
curl url           → HTTP request  
wget url           → download file  

---

## 9. Compression & Archiving

tar -cvf file.tar dir → create tar  
tar -xvf file.tar     → extract tar  
gzip file             → compress  
gunzip file.gz        → decompress  
zip file.zip file     → zip file  
unzip file.zip        → unzip  

---

## 10. Package Management

### Debian / Ubuntu
apt update  
apt upgrade  
apt install package  
apt remove package  

### RedHat / CentOS
yum install package  
yum remove package  

---

## 11. Logs & System Info (SOC Important)

journalctl          → system logs  
journalctl -xe      → error logs  
dmesg               → kernel messages  
/var/log/auth.log   → authentication logs  
/var/log/syslog     → system logs  

---

## 12. Security-Relevant Commands

cat /etc/passwd     → user accounts  
cat /etc/shadow     → password hashes  
find / -perm -4000  → SUID files  
find / -perm -2000  → SGID files  
crontab -l          → scheduled jobs  
chkconfig           → services (legacy)  
systemctl status service → service status  

---

## 13. Networking Services & Firewall

systemctl status sshd  
systemctl start sshd  
systemctl stop sshd  
iptables -L         → firewall rules  
ufw status          → firewall status  

---

## 14. Helpful Shortcuts

history             → command history  
!!                  → run last command  
!n                  → run command number  
Ctrl + C            → stop process  
Ctrl + Z            → pause process  
Ctrl + D            → logout  

