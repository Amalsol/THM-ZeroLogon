# TryHackMe – ZeroLogon

**Platform:** TryHackMe  
**Category:** Active Directory / Windows Security  
**Vulnerability:** CVE-2020-1472  
**Tools:** Kali Linux, Metasploit, Evil-WinRM, Mimikatz, FreeRDP

## Introduction

In this room, I explored ZeroLogon (CVE-2020-1472), a critical vulnerability affecting Microsoft's Netlogon Remote Protocol.

The challenge involved investigating a Windows Domain Controller, exploring Active Directory and understanding different Windows authentication mechanisms.

## Walkthrough

### 1. Identifying the ZeroLogon Module

I started by launching Metasploit and searching for the ZeroLogon module.

```bash
msfconsole
search zerologon
```

After locating the module, I selected it and checked its available configuration options.

```bash
use auxiliary/admin/dcerpc/cve_2020_1472_zerologon
show options
```

The module displayed information about the target host, NetBIOS name and Netlogon RPC port.

![Metasploit module configuration](images/01-metasploit.png)

### 2. Accessing the Windows Environment

After completing the vulnerability assessment in the lab, I established a remote Windows session using Evil-WinRM.

```bash
evil-winrm -i <TARGET_IP> -u administrator
```

Once connected, I explored the Administrator desktop:

```powershell
ls ..\Desktop
```

I also checked the lab's root flag:

```powershell
Get-Content ..\Desktop\root.txt
```

To explore Active Directory, I queried the Domain Admins group:

```powershell
(Get-ADGroup "Domain Admins" -Properties *).Member
```

This returned the members of the Domain Admins group.

![Evil-WinRM and Active Directory enumeration](images/02-evil-winrm.png)

### 3. Exploring the SAM Database

Next, I investigated Windows account information using Mimikatz.

The following commands illustrate the SAM inspection workflow without exposing credential extraction commands:

```powershell
.\Invoke-Mimikatz.ps1
```

The investigation helped me understand the role of the SAM database and the difference between local Windows accounts and Active Directory domain accounts.

**Important distinction:**

- SAM: Stores local Windows account information.
- NTDS.dit: Stores Active Directory database information.

![Mimikatz investigation](images/03-mimikatz.png)

### 4. Remote Desktop Verification

Finally, I explored remote desktop access through FreeRDP.

```bash
xfreerdp /v:<TARGET_IP> /u:administrator
```

During this part, I also learned about Restricted Admin Mode and how Windows security configurations can affect remote authentication.

The graphical session provided a final way to inspect the Windows environment and verify the lab result.

![FreeRDP final verification](images/04-freerdp.png)

## What I Learned

- Understanding CVE-2020-1472 and the Netlogon protocol.
- Working with Metasploit.
- Using Evil-WinRM for remote Windows administration.
- Enumerating Active Directory groups with PowerShell.
- Understanding SAM and NTDS.dit.
- Exploring Mimikatz and Windows security.
- Learning about Restricted Admin Mode and FreeRDP.

## Conclusion

This was my first documented TryHackMe cybersecurity lab.

It helped me gain practical exposure to Windows security, Active Directory and different penetration testing tools.

I also gained a better understanding of how authentication weaknesses can affect an entire Windows domain.

More hands-on labs and write-ups coming soon!

---

**Author:** Amal Soltani
