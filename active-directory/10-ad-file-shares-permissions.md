# Lab 10: File Shares and NTFS Permissions (AGDLP)

**Track:** Windows / Active Directory  **Time:** 60 min  **Needs:** dc01, fs01 (Windows Server, domain-joined, 10.99.30.20, VLAN 30), win11-01, users from Lab 08

## Objective

Publish a file share the way it is done in real environments: accounts go in global groups, global groups go in domain local groups, and the domain local group gets the permission. Then prove who can and cannot get in.

## Concepts

- **AGDLP**: **A**ccounts into **G**lobal groups, Global groups into **D**omain **L**ocal groups, Domain Local groups get **P**ermissions. Changing who has access later is a group-membership change, never a permissions change.
- Two permission layers apply to a share: **share permissions** (over the network only) and **NTFS permissions** (always). The effective access is the **more restrictive** of the two. Common practice: share = Everyone/Authenticated Users Full Control, and manage access with NTFS.
- Permissions inherit from the parent folder. Deny beats allow, but avoid Deny; it is hard to reason about.

## Steps

1. **Join `fs01`** to the domain (same as Lab 09 step 2) and move it to `OU=Servers`.
2. **Create the domain local groups** for the resource, on `dc01`:
   ```
   PS> New-ADGroup -Name "DL-Finance-Share-RW" -GroupScope DomainLocal -Path "OU=Groups,OU=Corp,DC=corp,DC=lab,DC=test"
   PS> New-ADGroup -Name "DL-Finance-Share-RO" -GroupScope DomainLocal -Path "OU=Groups,OU=Corp,DC=corp,DC=lab,DC=test"
   PS> Add-ADGroupMember DL-Finance-Share-RW -Members GG-Finance
   PS> Add-ADGroupMember DL-Finance-Share-RO -Members GG-IT
   ```
3. **Create the folder and share** on `fs01`:
   ```
   PS> New-Item -ItemType Directory -Path D:\Shares\Finance -Force   # use C:\ if no D:
   PS> New-SmbShare -Name Finance -Path D:\Shares\Finance -FullAccess "Authenticated Users" -FolderEnumerationMode AccessBased
   ```
   `AccessBased` enumeration hides folders a user cannot open.
4. **Set NTFS permissions**, break inheritance first, then grant only what is needed:
   ```
   PS> $p = "D:\Shares\Finance"
   PS> icacls $p /inheritance:r
   PS> icacls $p /grant "CORP\Domain Admins:(OI)(CI)F" "SYSTEM:(OI)(CI)F" "CORP\DL-Finance-Share-RW:(OI)(CI)M" "CORP\DL-Finance-Share-RO:(OI)(CI)RX"
   PS> icacls $p
   ```
   `(OI)(CI)` applies to files and subfolders; `M` is modify, `RX` is read and execute, `F` is full.
5. **Home folders.** Create `D:\Shares\home`, share it as `home`, and give users modify on their own folder only (create `\\fs01\home\<username>` per user and grant each user `(OI)(CI)M` on their own). Map `H:` with the GPO from Lab 09.
6. **Test from `win11-01`** as each user:
   ```
   PS> net use F: \\fs01\Finance
   PS> New-Item F:\test-$env:USERNAME.txt
   ```
   `bbrown` (Finance) can create the file. `ddavis` (IT) can read but not create. `aadams` (HelpDesk, in neither group) gets *Access is denied*.

## Verify

```
PS> Get-SmbShare Finance | select Name, Path, FolderEnumerationMode
PS> (Get-Acl D:\Shares\Finance).Access | ft IdentityReference, FileSystemRights, AccessControlType
PS> Get-SmbSession
```
On the client, `whoami /groups` after a **fresh logon** (group membership is read into the logon token; a user added to a group must sign out and in).

## Break it

- Add `aadams` to `GG-Finance` and test again *without* logging off. Then log off and on. Explain the difference.
- Change the share permission to Read for Authenticated Users but leave NTFS at Modify. What can `bbrown` do over the network? Explain "most restrictive wins".
- Look at `Effective Access` in the folder's Advanced Security dialog for a user.

## Write-up

Draw the AGDLP chain for the Finance share (users, GG, DL, permission). Add a table of test results: user, expected, actual.
