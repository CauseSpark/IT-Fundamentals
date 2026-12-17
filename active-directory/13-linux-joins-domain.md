# Lab 13: Join a Linux Host to the Domain

**Track:** Windows / Active Directory + Linux  **Time:** 45 min  **Needs:** dc01, lnx01 (VLAN 10), firewall rules from Lab 09 allowing VLAN 10 to `dc01`

## Objective

Authenticate Linux logins against Active Directory with `realmd` and `sssd`, and control who may log in and who may use sudo through AD groups.

## Steps

1. **DNS first.** `lnx01` must use `10.99.30.10` for DNS (set in DHCP or `/etc/systemd/resolved.conf`). Then:
   ```
   $ dig +short SRV _ldap._tcp.corp.lab.test
   $ ping -c1 dc01.corp.lab.test
   ```
2. **Install packages.**
   ```
   # apt install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit krb5-user
   ```
   When prompted for the Kerberos realm, enter `CORP.LAB.TEST`.
3. **Discover and join.**
   ```
   # realm discover corp.lab.test
   # realm join --user=Administrator corp.lab.test
   # realm list
   ```
4. **Home directories on first login.**
   ```
   # pam-auth-update --enable mkhomedir
   ```
5. **Test an AD login.**
   ```
   $ id ddavis@corp.lab.test
   $ su - ddavis@corp.lab.test
   ```
   By default `sssd` uses fully qualified names. If you want short names, set `use_fully_qualified_names = False` in `/etc/sssd/sssd.conf` and `# systemctl restart sssd`.
6. **Limit who can log in.** Allow only the IT group:
   ```
   # realm deny --all
   # realm permit -g GG-IT@corp.lab.test
   ```
   Test with `ddavis` (allowed) and `bbrown` (denied). Check `journalctl -u sssd -n 30`.
7. **Give an AD group sudo.**
   ```
   # visudo -f /etc/sudoers.d/ad-it
   %GG-IT@corp.lab.test ALL=(ALL) ALL
   ```
   (If the group name contains spaces or you use short names, escape or match accordingly.) `sudo -l` as `ddavis` confirms.
8. **Check what you got in AD**: on `dc01`, `Get-ADComputer lnx01` exists and `Get-ADComputer lnx01 -Properties OperatingSystem | select OperatingSystem`.

## Verify

- `realm list` shows `configured: kerberos-member` and `login-policy: allow-permitted-logins`.
- `ddavis` logs in with their AD password, gets a home directory, and can sudo. `bbrown` is refused. Disabling `ddavis` in AD stops new logins within the sssd cache timeout.

## Break it

- Skew time on `lnx01` by 10 minutes and run `kinit ddavis@CORP.LAB.TEST`. Read the error.
- Point DNS at `rtr01` and re-run `realm discover`. Explain what you see.
- Disable the computer account in AD and watch `sssd` fail.

## Write-up

Record the login policy you chose, the AD groups it depends on, and why centralizing Linux logins in AD reduces the work when someone leaves the company.
