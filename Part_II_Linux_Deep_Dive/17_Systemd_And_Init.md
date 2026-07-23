# Chapter 17: Systemd and Init Systems

---

## 17.1 What Is Init?

The init system is PID 1 — the first user-space process. It starts all other services and manages the system lifecycle.

## 17.2 systemd Unit Types

| Unit Type | Extension | Purpose |
|-----------|-----------|---------|
| Service | `.service` | Daemons and services |
| Socket | `.socket` | Socket-based activation |
| Timer | `.timer` | Scheduled tasks (cron replacement) |
| Mount | `.mount` | Filesystem mount points |
| Target | `.target` | Groups of units (like runlevels) |
| Path | `.path` | File system path monitoring |
| Slice | `.slice` | Resource management groups |

## 17.3 Service Management

```bash
systemctl start/stop/restart/reload nginx
systemctl status nginx
systemctl enable/disable nginx
systemctl is-active/is-enabled nginx
systemctl list-units --type=service --state=running
systemctl list-unit-files --type=service
systemctl list-dependencies nginx
systemctl mask/unmask dangerous-service    # Completely prevent starting
```

## 17.4 Writing a Custom Service

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Custom Application
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=appuser
Group=appgroup
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/server --port 8080
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal

# Security hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/myapp
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now myapp
```

## 17.5 Timers (Cron Replacement)

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Daily Backup

[Timer]
OnCalendar=*-*-* 02:00:00    # Every day at 2 AM
Persistent=true                # Run missed timers on boot

[Install]
WantedBy=timers.target
```

## 17.6 Journalctl (Logging)

```bash
journalctl -u nginx                     # Logs for specific service
journalctl -u nginx --since "1 hour ago"
journalctl -f                            # Follow (tail -f equivalent)
journalctl -p err                        # Only errors and above
journalctl -b                            # Current boot
journalctl --disk-usage                  # Log storage usage
journalctl --vacuum-size=500M            # Trim logs to 500MB
```

---

**Next**: [Chapter 18: Linux Security →](./18_Linux_Security.md)
