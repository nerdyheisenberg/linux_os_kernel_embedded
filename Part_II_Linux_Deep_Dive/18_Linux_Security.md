# Chapter 18: Linux Security

---

## 18.1 User and Permission Model

```bash
# User management
useradd -m -s /bin/bash newuser
passwd newuser
usermod -aG sudo newuser
userdel -r olduser

# sudo configuration (visudo)
# user  hosts=(runas) commands
user1   ALL=(ALL)     ALL                    # Full sudo
user2   ALL=(ALL)     /usr/bin/systemctl     # Only systemctl
user3   ALL=(ALL)     NOPASSWD: ALL          # No password prompt
```

## 18.2 Linux Capabilities

Instead of full root, grant specific capabilities:

```bash
# Common capabilities
# CAP_NET_BIND_SERVICE — Bind to ports < 1024
# CAP_NET_RAW          — Raw sockets (ping)
# CAP_SYS_ADMIN        — Broad admin (avoid!)
# CAP_DAC_OVERRIDE     — Bypass file permissions

setcap cap_net_bind_service=+ep /usr/bin/myapp
getcap /usr/bin/myapp
getpcaps <PID>
```

## 18.3 SELinux and AppArmor

**SELinux** (RHEL/Fedora): Mandatory Access Control using security contexts.
```bash
getenforce                           # Check mode
setenforce 0                         # Permissive (temporary)
ls -Z /var/www/html/                 # View security contexts
restorecon -Rv /var/www/html/        # Fix contexts
```

**AppArmor** (Ubuntu/SUSE): Profile-based confinement.
```bash
aa-status                            # Show profiles
aa-enforce /etc/apparmor.d/usr.sbin.nginx
aa-complain /etc/apparmor.d/usr.sbin.nginx
```

## 18.4 Namespaces and cgroups

**Namespaces** = isolation (what a process can see)
**cgroups** = resource limits (what a process can use)

```bash
# cgroups v2
mkdir /sys/fs/cgroup/mygroup
echo "200M" > /sys/fs/cgroup/mygroup/memory.max       # 200MB memory limit
echo "50000 100000" > /sys/fs/cgroup/mygroup/cpu.max   # 50% CPU
echo $$ > /sys/fs/cgroup/mygroup/cgroup.procs          # Add current shell
```

## 18.5 SSH Security

```bash
# /etc/ssh/sshd_config hardening
PermitRootLogin no
PasswordAuthentication no        # Key-based only
MaxAuthTries 3
AllowUsers deploy admin
Port 2222                        # Non-standard port

# Generate SSH key
ssh-keygen -t ed25519 -C "user@host"
ssh-copy-id user@server
```

## 18.6 Firewall Best Practices

```bash
# UFW (Ubuntu Uncomplicated Firewall)
ufw default deny incoming
ufw default allow outgoing
ufw allow ssh
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
ufw status verbose
```

## 18.7 Security Auditing

```bash
# Find SUID files (potential privilege escalation)
find / -perm -4000 -type f 2>/dev/null

# Find world-writable files
find / -perm -002 -type f 2>/dev/null

# Check for failed login attempts
journalctl -u sshd | grep "Failed"
lastb                               # Failed login attempts
last                                 # Successful logins

# Audit system
ausearch -m LOGIN --start today      # Login events
aureport --auth                      # Authentication report
```

---

**Part II Complete!** 🎉 You now have a solid understanding of Linux.

**Next**: [Part III: Linux Kernel → Chapter 19](../Part_III_Linux_Kernel/19_Kernel_Architecture.md)
