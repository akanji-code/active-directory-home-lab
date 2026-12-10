# Active Directory Home Lab – Service Desk Simulation

A small company network built on my own PC to practise the tickets an IT service desk handles every day.

## Lab setup

| Machine | OS | Role |
| --- | --- | --- |
| DC01 | Windows Server | Domain controller, DNS, file server (`lab.local`) |
| PC01 | Windows 11 | Domain-joined client |

- Hypervisor: VirtualBox, with snapshots taken before risky changes so I could roll back
- Domain: `lab.local`
- OU structure: `LabCompany → Users`, with security groups `Sales`, `HR` and `IT-Support`

## Tickets resolved

Each ticket follows the same format a service desk uses: issue, what I did, result.

### Ticket 1 – "I forgot my password"
- **Issue:** User can't log in after forgetting their password.
- **Action:** Reset the password in Active Directory Users and Computers (ADUC) and ticked "User must change password at next logon".
- **Result:** User logged in on PC01 and set a new password.

![Password must be changed at next sign-in](screenshots/01-password-must-change.png)

### Ticket 2 – "My account is locked"
- **Issue:** User locked out after too many wrong passwords.
- **Action:** Set an account lockout threshold of 5 in the Default Domain Policy, applied it with `gpupdate /force`, reproduced the lockout, then unlocked the account in ADUC.
- **Result:** User logged in with the correct password.

![Lockout threshold set to 5 in the Default Domain Policy](screenshots/02a-lockout-policy.png)

![Account shown as locked out in ADUC](screenshots/02b-account-locked.png)

### Ticket 3 – "New starter joining Sales on Monday"
- **Issue:** New employee needs an account and access.
- **Action:** Created the user in `LabCompany → Users` and added them to the `Sales` group.
- **Result:** New starter logged in on PC01 with Sales access.

![Sales group members](screenshots/03-sales-group-members.png)

### Ticket 4 – "Staff member has left – remove access"
- **Issue:** Leaver's access must be removed.
- **Action:** Disabled the account, moved it to a `Disabled Users` OU, then forced sign-out of the active session.
- **What I learned:** Disabling an account doesn't end sessions that are already signed in. The user kept access until they signed out, so a full leaver process also resets the password, removes group memberships and ends active sessions.
- **Result:** Login blocked with "Your account has been disabled".

![Disabled account moved to the Disabled Users OU](screenshots/04a-disabled-users-ou.png)

![Disabled account blocked at sign-in](screenshots/04b-account-disabled-login.png)

### Ticket 5 – "Sales need a shared drive"
- **Issue:** Sales team needs a shared folder mapped automatically.
- **Action:** Created `\\DC01\Sales`, set share and NTFS (Security) permissions for the Sales group only, and created a GPO that maps it as `S:` using item-level targeting so only Sales members get the drive.
- **Result:** Sales users see the S: drive; HR users don't and get "Access denied" if they browse to it.

![S: drive mapped for a Sales user](screenshots/05a-s-drive.png)

![gpresult /r showing the applied GPOs and Sales group membership](screenshots/05b-gpresult.png)

### Ticket 6 – "Block access to Control Panel for staff"
- **Issue:** Staff shouldn't be able to change system settings.
- **Action:** Created and linked a GPO that prohibits access to Control Panel and PC settings for the Users OU.
- **Result:** Staff see a restriction message when opening Control Panel.

![Control Panel blocked by Group Policy](screenshots/06-control-panel-blocked.png)

### Ticket 7 – "I can't reach the network"
- **Issue:** User sees "We can't sign you in with this credential because your domain isn't available."
- **Diagnosis:** `ipconfig /all` showed DNS set to 8.8.8.8. `ping` to the gateway and the internet worked, but `nslookup lab.local` failed. `nslookup lab.local <DC01 IP>` worked.
- **Resolution:** Set DNS back to DC01 (192.168.1.100) with `netsh interface ipv4 set dnsservers`, confirmed `nslookup lab.local` now resolves, ran `ipconfig /flushdns` and `gpupdate /force`, and confirmed login.
- **Root cause:** Client using the wrong DNS server, so it couldn't find the domain controller.

![Domain unavailable at sign-in](screenshots/07-domain-unavailable.png)

![nslookup failing against 8.8.8.8, then resolving after DNS was set to DC01](screenshots/07b-nslookup-fix.png)

## Skills demonstrated

Active Directory (users, groups, OUs), Group Policy, account lockout policy, onboarding and offboarding, share and NTFS permissions, mapped drives, DNS troubleshooting (`ipconfig`, `ping`, `nslookup`), VirtualBox snapshots, ticket documentation.
