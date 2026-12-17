# Lab 06: systemd, Logs, Timers and a Host Firewall

**Track:** Linux  **Time:** 60 min  **Needs:** lnx01

## Objective

Run your own service under systemd, read its logs, schedule a job with a timer, rotate logs, and restrict inbound traffic with a host firewall.

## Steps

1. **A small service.** Create `/usr/local/bin/heartbeat.sh`:
   ```
   #!/bin/bash
   while true; do logger -t heartbeat "alive $(date +%T)"; sleep 10; done
   ```
   `# chmod 755 /usr/local/bin/heartbeat.sh`
2. **Unit file** `/etc/systemd/system/heartbeat.service`:
   ```
   [Unit]
   Description=Heartbeat logger
   After=network.target

   [Service]
   ExecStart=/usr/local/bin/heartbeat.sh
   Restart=on-failure
   DynamicUser=yes
   NoNewPrivileges=yes
   ProtectSystem=strict

   [Install]
   WantedBy=multi-user.target
   ```
   ```
   # systemctl daemon-reload
   # systemctl enable --now heartbeat
   # systemctl status heartbeat
   ```
3. **Logs.**
   ```
   # journalctl -u heartbeat -f              # follow
   # journalctl -t heartbeat --since "5 min ago"
   # journalctl -p err -b                    # errors this boot
   # journalctl --disk-usage
   ```
4. **Self-heal test.** Kill the process two ways and watch what systemd does: `# pkill -f heartbeat.sh` (SIGTERM counts as a clean exit, so `Restart=on-failure` does **not** restart it) then `# pkill -9 -f heartbeat.sh` (SIGKILL is a failure, so it restarts). Change to `Restart=always` and repeat. Explain the difference.
5. **A timer instead of cron.** `/etc/systemd/system/diskcheck.service`:
   ```
   [Service]
   Type=oneshot
   ExecStart=/bin/sh -c 'df -h / | logger -t diskcheck'
   ```
   `/etc/systemd/system/diskcheck.timer`:
   ```
   [Timer]
   OnCalendar=*:0/5
   Persistent=true
   [Install]
   WantedBy=timers.target
   ```
   ```
   # systemctl daemon-reload && systemctl enable --now diskcheck.timer
   # systemctl list-timers
   ```
   Compare with the classic form: `crontab -e` with `*/5 * * * * df -h / | logger -t diskcheck`. Know both; cron is everywhere.
6. **Rotate a log.** Make `/etc/logrotate.d/myapp`:
   ```
   /var/log/myapp/*.log {
       weekly
       rotate 4
       compress
       missingok
       notifempty
   }
   ```
   Test with `# logrotate -d /etc/logrotate.d/myapp` (debug, changes nothing).
7. **Host firewall (nftables).** Default-drop inbound, allow SSH from the Servers VLAN and replies:
   ```
   # cat > /etc/nftables.conf <<'EOF'
   flush ruleset
   table inet filter {
     chain input {
       type filter hook input priority 0; policy drop;
       ct state established,related accept
       iif lo accept
       ip protocol icmp accept
       ip saddr 10.99.30.0/24 tcp dport 22 accept
     }
   }
   EOF
   # nft -c -f /etc/nftables.conf && systemctl enable --now nftables
   ```
   Keep your console session open until you have tested a new SSH connection.

## Verify

- `systemctl is-active heartbeat` prints `active` and logs appear in `journalctl`.
- `list-timers` shows the next run time of `diskcheck`.
- `ss -tlnp` shows what is listening; the firewall allows only what you intended (test with `nc -zv`).

## Break it

Put a typo in `ExecStart`, run `daemon-reload` and `start`, then find the reason with `systemctl status` and `journalctl -xeu heartbeat`. Fix it. Note how fast you found it using only logs.

## Write-up

List each service on the box (from `ss -tlnp`), who needs to reach it, and the firewall rule that matches.
