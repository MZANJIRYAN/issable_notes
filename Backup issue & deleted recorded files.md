
# 🧾 Issabel PBX – Maintenance Procedure

## 1️⃣ Cancel a Running Backup Process

When a backup was accidentally started and is consuming large disk space, follow these steps to safely stop it:

```bash
ps aux | grep -i backup
```

Example output:

```
root     20340  1.3  0.2 340248 18552 ? S 11:21 /usr/bin/php /usr/share/issabel/privileged/backupengine ...
root     20380  1.9  0.0  19976 1320 ? R 11:22 tar -czf /var/www/backup/backup/var.spool.asterisk.monitor.tgz monitor
```

Terminate all related processes:

```bash
pkill -f backupengine
pkill -f issabel-helper
pkill -f tar
```

or manually:

```bash
kill -9 20337 20338 20339 20340 20379 20380
```

Verify:

```bash
ps aux | grep -i backup
ps aux | grep tar
```

Only the `grep` process itself should remain.

---

## 2️⃣ Delete Temporary and Partial Backup Files

Issabel stores temporary backup files in:

```
/var/www/backup/
```

Check disk usage:

```bash
du -sh /var/www/backup/*
```

Remove incomplete or unnecessary archives:

```bash
rm -f /var/www/backup/*.tar
rm -f /var/www/backup/backup/*.tgz
```

If needed:

```bash
rm -rf /var/www/backup/backup/*
```

Confirm freed space:

```bash
df -h
```

---

## 3️⃣ Disable Scheduled Automatic Backups (Optional)

Check cron jobs:

```bash
crontab -l | grep backup
```

Edit and comment out the backup line:

```bash
crontab -e
# Comment the backup schedule with #
```

Or via Web GUI:

```
System → Backup/Restore → Schedule → Disable
```

---

## 4️⃣ Delete Old Call Recordings (Older than 30 Days)

Issabel stores recordings in:

```
/var/spool/asterisk/monitor/
```

### 🔹 Check which files will be removed (safe preview):

```bash
find /var/spool/asterisk/monitor/ -type f -mtime +30 -ls | head -n 20
```

### 🔹 Delete recordings older than 30 days:

```bash
find /var/spool/asterisk/monitor/ -type f -mtime +30 -delete
```

If stored by date in folders:

```bash
find /var/spool/asterisk/monitor/ -type d -mtime +30 -exec rm -rf {} +
```

Check space usage:

```bash
df -h /var
du -sh /var/spool/asterisk/monitor/
```

---

## 5️⃣ Automate the Cleanup (Daily Cron Job)

Create a daily cleanup script:

```bash
nano /etc/cron.daily/cleanup_recordings
```

Add:

```bash
#!/bin/bash
find /var/spool/asterisk/monitor/ -type f -mtime +30 -delete
```

Make it executable:

```bash
chmod +x /etc/cron.daily/cleanup_recordings
```

From now on, recordings older than 30 days will be automatically deleted every day.

---

## 6️⃣ Verify System Health

After stopping the backup and cleaning files, verify that core services are running:

```bash
service httpd status
service asterisk status
```

Both should show **active (running)**.

---

### ✅ Summary

| Task                       | Command / Action                                               |
| -------------------------- | -------------------------------------------------------------- |
| Stop ongoing backup        | `pkill -f backupengine`                                        |
| Remove temp backups        | `rm -f /var/www/backup/*.tar`                                  |
| Delete recordings >30 days | `find /var/spool/asterisk/monitor/ -type f -mtime +30 -delete` |
| Automate cleanup           | `/etc/cron.daily/cleanup_recordings`                           |
| Check free space           | `df -h`                                                        |
| Verify services            | `service asterisk status`                                      |


