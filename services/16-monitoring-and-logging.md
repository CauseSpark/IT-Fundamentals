# Lab 16: Uptime Monitoring and Central Logging

**Track:** Services  **Time:** 60 min  **Needs:** mon01 (Debian, 10.99.30.40), plus at least `web01` and `dc01` as monitoring targets

## Objective

Know a service is down before a user tells you, and keep logs from multiple machines in one place. These are the "monitoring" and "logging" items on every planned-work list.

## Part A: Uptime monitoring with Uptime Kuma

1. Install Docker on `mon01` (`# apt install docker.io docker-compose` or the official repo) and run:
   ```
   # docker run -d --restart=always -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:1
   ```
   (Check the project's current image tag on its release page. Keep the port reachable only from your admin VLAN.)
2. Browse to `http://10.99.30.40:3001` from the admin machine, create the admin account, and add monitors:
   - HTTP(s): `https://web01.corp.lab.test` (expect 200, check certificate expiry).
   - TCP port: `dc01` on 389 and 445.
   - Ping: `rtr01`.
   - DNS: resolve `web01.corp.lab.test` against `10.99.30.10`, expect `10.99.30.30`.
3. Set an alert channel (email via a test SMTP, or a webhook to a chat app) and a heartbeat interval of 60 seconds.
4. **Test it:** `# systemctl stop nginx` on `web01`. Time how long until the alert fires. Start it again and confirm the recovery notice.

## Part B: Central syslog with rsyslog

1. On `mon01`, accept logs over TCP 514 (restrict to your lab network):
   ```
   # apt install rsyslog
   # cat > /etc/rsyslog.d/10-remote.conf <<'EOF'
   module(load="imtcp")
   input(type="imtcp" port="514")
   template(name="PerHost" type="string" string="/var/log/remote/%HOSTNAME%/%PROGRAMNAME%.log")
   if $fromhost-ip startswith '10.99.' then ?PerHost
   & stop
   EOF
   # mkdir -p /var/log/remote && systemctl restart rsyslog
   ```
   Allow TCP 514 to `mon01` from the other VLANs in `rtr01`'s firewall, and in `mon01`'s host firewall.
2. On each Linux client (`web01`, `lnx01`):
   ```
   # echo '*.* @@10.99.30.40:514' > /etc/rsyslog.d/90-forward.conf
   # systemctl restart rsyslog
   $ logger -t labtest "hello from $(hostname)"
   ```
3. Confirm on `mon01`: `# tail /var/log/remote/*/labtest.log`.
4. **Windows logs.** On `dc01` and `win11-01`, list failed logons: `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 5`. Shipping Windows events centrally (Windows Event Forwarding or an agent) is the next step; note the options in your write-up.
5. **See something real.** Generate failed SSH logins against `web01` from `lnx01` (`ssh nouser@web01`) and find them centrally: `# grep -r "Failed password\|Invalid user" /var/log/remote/web01/`.

## Verify

- Stopping a service causes an alert, and restoring it causes a recovery message.
- A log line written on any client shows up on `mon01` within seconds.

## Break it

Block TCP 514 at the firewall and test whether the clients lose logs or queue them. Look up `rsyslog` queue settings (`action.resumeRetryCount`, disk-assisted queues) and decide what behaviour you want. Silent log loss is a security and compliance problem.

## Write-up

List what you monitor, how often, who gets alerted, and what you do **not** monitor yet (gaps are normal; unlisted gaps are the risk). Add a retention line for logs: how long you keep them and where.
