# Lab 08: OUs, Users, Groups and Delegation

**Track:** Windows / Active Directory  **Time:** 60 min  **Needs:** dc01 from Lab 07

## Objective

Structure the directory with Organizational Units, create users and groups (individually and in bulk), set password policy, and delegate a limited task to a help desk without making them Domain Admins.

## Concepts

- **OU**: a container you can apply Group Policy to and delegate control of. **Groups** are for permissions. Don't confuse the two: you link policies to OUs and grant access to groups.
- Default `Users` and `Computers` containers are not OUs; you cannot link GPOs to them. Create your own OUs and use them.
- Group scope: **Global** (collects users), **Domain Local** (grants access to a resource), **Universal** (cross-domain). The AGDLP pattern is in Lab 10.

## Steps

1. **Build the structure.**
   ```
   PS> $base = "DC=corp,DC=lab,DC=test"
   PS> New-ADOrganizationalUnit -Name "Corp" -Path $base
   PS> "Users","Computers","Groups","Servers","Admins" | % { New-ADOrganizationalUnit -Name $_ -Path "OU=Corp,$base" }
   ```
   Check in Active Directory Users and Computers (`dsa.msc`) with Advanced Features on.
2. **Groups.**
   ```
   PS> "GG-Finance","GG-HelpDesk","GG-IT" | % { New-ADGroup -Name $_ -GroupScope Global -GroupCategory Security -Path "OU=Groups,OU=Corp,$base" }
   ```
3. **A single user.**
   ```
   PS> $pw = Read-Host -AsSecureString "Password"
   PS> New-ADUser -Name "Alice Adams" -SamAccountName aadams -UserPrincipalName aadams@corp.lab.test -Path "OU=Users,OU=Corp,$base" -AccountPassword $pw -Enabled $true -ChangePasswordAtLogon $true
   PS> Add-ADGroupMember -Identity GG-HelpDesk -Members aadams
   ```
4. **Bulk create from CSV.** Make `users.csv`:
   ```
   First,Last,Sam,Dept
   Bob,Brown,bbrown,Finance
   Carol,Clark,cclark,Finance
   Dan,Davis,ddavis,IT
   ```
   ```
   PS> $pw = Read-Host -AsSecureString "Initial password"
   PS> Import-Csv .\users.csv | % {
     New-ADUser -Name "$($_.First) $($_.Last)" -GivenName $_.First -Surname $_.Last `
       -SamAccountName $_.Sam -UserPrincipalName "$($_.Sam)@corp.lab.test" `
       -Department $_.Dept -Path "OU=Users,OU=Corp,$base" `
       -AccountPassword $pw -Enabled $true -ChangePasswordAtLogon $true
     Add-ADGroupMember -Identity "GG-$($_.Dept)" -Members $_.Sam }
   ```
5. **Query.**
   ```
   PS> Get-ADUser -Filter * -SearchBase "OU=Users,OU=Corp,$base" -Properties Department | ft Name, Department
   PS> Get-ADGroupMember GG-Finance | select Name
   PS> Search-ADAccount -LockedOut
   ```
6. **Password policy.** The Default Domain Policy sets the domain-wide policy. Open Group Policy Management (`gpmc.msc`), edit it, and under Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies set minimum length 14, lockout threshold 5, lockout duration 15 min. Apply with `gpupdate /force` and check with `Get-ADDefaultDomainPasswordPolicy`.
7. **Delegate** password resets to the help desk. In ADUC right-click `OU=Users` > Delegate Control > add `GG-HelpDesk` > "Reset user passwords and force password change at next logon". Test as `aadams` using `Set-ADAccountPassword` on `bbrown` (works), then on a Domain Admin account (denied).

## Verify

- `Get-ADOrganizationalUnit -Filter * | select Name` shows your tree.
- Users are in the right groups; a locked-out account can be unlocked by `aadams` but she cannot touch accounts outside `OU=Users`.

## Break it

Move `bbrown` to the default `Users` container, then `gpupdate` on a client in Lab 09 and see which policies stop applying. This is why OU design matters.

## Write-up

Draw your OU tree and a table of groups, members and what each group is for. Explain why help desk got delegation instead of Domain Admin.
