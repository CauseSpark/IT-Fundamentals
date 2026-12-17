# Lab 05: Linux Users, Permissions and SSH Keys

**Track:** Linux  **Time:** 60 min  **Needs:** lnx01 and a second Linux VM (`lnx02`) to SSH from

## Objective

Create users and groups, control access with permissions and sudo, then replace SSH passwords with keys and harden `sshd` without locking yourself out.

## Concepts

- Permissions are three triplets (owner, group, other) of read(4) write(2) execute(1). `640` = owner rw, group r, others nothing.
- On a **directory**, `x` means "may enter", `r` means "may list", `w` means "may create or delete entries".
- Special bits: setgid on a directory (`2775`) makes new files inherit the directory's group. Sticky bit (`1777`, like `/tmp`) stops users deleting each other's files.

## Steps

1. **Users and groups.**
   ```
   # groupadd helpdesk
   # groupadd finance
   # useradd -m -s /bin/bash -G helpdesk alice
   # useradd -m -s /bin/bash -G finance bob
   # passwd alice     # set a lab password
   # id alice
   ```
2. **Shared directory with setgid.**
   ```
   # mkdir -p /srv/finance
   # chown root:finance /srv/finance
   # chmod 2770 /srv/finance
   # ls -ld /srv/finance
   ```
   As `bob`: create a file in it, check it has group `finance`. As `alice`: try to list the directory (should be denied).
3. **umask.** Check `umask` (typically `0022`). Create a file as `bob` and note its mode. Change to `umask 007` in the session, create another, and compare. Explain why `2770` plus `umask 007` suits a team folder.
4. **sudo, the right way.** Never edit `/etc/sudoers` directly. Use a drop-in:
   ```
   # visudo -f /etc/sudoers.d/helpdesk
   %helpdesk ALL=(root) /usr/bin/systemctl restart nginx, /usr/bin/journalctl
   ```
   As `alice`, `sudo -l` shows exactly what she can run. Try a command not on the list.
5. **SSH keys.** On `lnx02`, as your user:
   ```
   $ ssh-keygen -t ed25519 -C "lab key"
   $ ssh-copy-id alice@lnx01
   $ ssh alice@lnx01
   ```
6. **Harden sshd.** Keep this session open and test from a **second** terminal before closing anything. Create `/etc/ssh/sshd_config.d/10-hardening.conf`:
   ```
   PasswordAuthentication no
   PermitRootLogin no
   PubkeyAuthentication yes
   MaxAuthTries 3
   AllowGroups helpdesk finance sudo
   ```
   ```
   # sshd -t && systemctl reload ssh
   # sshd -T | grep -Ei 'passwordauth|permitroot|maxauth|allowgroups'
   ```
7. Confirm the effective settings with `sshd -T`, not the file, since earlier files in `sshd_config.d/` win.

## Verify

- `bob` can write in `/srv/finance`, `alice` cannot.
- `alice` can restart nginx via sudo and nothing else.
- Password login over SSH is refused; key login works.

## Break it

- Remove `x` from a parent directory and see what breaks beneath it.
- Add a user not in `AllowGroups` and try to log in. Find the denial in `journalctl -u ssh`.
- Set `chmod 777 ~/.ssh` and observe `sshd` refuse your key (StrictModes). Read the log message.

## Write-up

Record who can access what as a small matrix (user x resource), plus the sshd settings you changed and why.
