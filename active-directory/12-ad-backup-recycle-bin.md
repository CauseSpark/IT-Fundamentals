# Lab 12: Recycle Bin, System State Backup and Restore

**Track:** Windows / Active Directory  **Time:** 60 min  **Needs:** dc01 with an extra virtual disk (20 GB) for backups

## Objective

Recover from the two most common AD disasters: someone deleted an object, and the domain controller itself is damaged. Practice both before you need them.

## Concepts

- **AD Recycle Bin** keeps deleted objects with all their attributes (including group memberships) so you can restore them intact. Once enabled it cannot be disabled.
- **System State** backup captures AD, SYSVOL and the registry on a DC. It is what you restore from if all DCs are lost.
- **Authoritative vs non-authoritative restore.** Non-authoritative: the restored DC receives newer changes from its partners. Authoritative: you mark objects so the restored version wins and replicates out. With one DC the difference is academic; know the terms.
- DSRM (Directory Services Restore Mode) is the offline boot mode used for restores. The password set in Lab 07 is what you need.

## Part A: Recycle Bin

1. Enable it (forest level):
   ```
   PS> Enable-ADOptionalFeature -Identity "Recycle Bin Feature" -Scope ForestOrConfigurationSet -Target corp.lab.test -Confirm:$false
   ```
2. "Accidentally" delete a user who is in a group:
   ```
   PS> Get-ADUser bbrown -Properties MemberOf | select -Expand MemberOf
   PS> Remove-ADUser bbrown -Confirm:$false
   ```
3. Restore:
   ```
   PS> Get-ADObject -Filter 'samAccountName -eq "bbrown"' -IncludeDeletedObjects | Restore-ADObject
   PS> Get-ADUser bbrown -Properties MemberOf | select -Expand MemberOf
   ```
   Group membership and attributes come back. Without the Recycle Bin you would get an empty, reset object.
4. Protect OUs from accidental deletion: `Get-ADOrganizationalUnit -Filter * -Properties ProtectedFromAccidentalDeletion | ft Name, ProtectedFromAccidentalDeletion`, and set `Set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $true` where false.

## Part B: System State backup and restore

1. Install and run a backup to the second disk (appears as `E:` after you initialize and format it):
   ```
   PS> Install-WindowsFeature Windows-Server-Backup
   PS> wbadmin start systemstatebackup -backupTarget:E: -quiet
   PS> wbadmin get versions
   ```
2. **Make a change after the backup:** create user `zed` and a new OU `Temp`.
3. **Restore in DSRM:**
   ```
   PS> bcdedit /set safeboot dsrepair
   PS> Restart-Computer
   ```
   Log on as `.\Administrator` with the DSRM password, then:
   ```
   PS> wbadmin get versions
   PS> wbadmin start systemstaterecovery -version:<version-id> -quiet
   ```
   When it finishes, switch back to normal boot (`bcdedit /deletevalue safeboot`) and reboot. In a single-DC lab a non-authoritative restore is enough. Confirm `zed` and `Temp` are gone (they were created after the backup).
4. If you want to try an authoritative restore, in DSRM run `ntdsutil`, `activate instance ntds`, `authoritative restore`, `restore object "CN=zed,OU=Users,OU=Corp,DC=corp,DC=lab,DC=test"`.

## Verify

- `Get-ADOptionalFeature "Recycle Bin Feature" | select EnabledScopes` is not empty.
- After step B3: `Get-ADUser zed` fails, `dcdiag /q` is clean, clients can still log on.

## Break it

Boot into DSRM with a **wrong** password to see why the DSRM password must be stored safely, then reset it from a normal boot with `ntdsutil "set dsrm password" "reset password on server null" q q`. Also delete a user **before** enabling the Recycle Bin (use a throwaway account) and compare what comes back with the Recycle Bin restore.

## Write-up

Write a one-page recovery runbook: "A user was deleted" and "The DC will not boot", each with exact commands, who can run them, and how long it took you.
