
In this room, our focus will be on activities that are carried out once we have access to an authenticated account.


Upon completing this room, you will learn about:

- AS-REP Roasting
- Using the `net` command for enumeration among others
- Enumeration using the ActiveDirectory PowerShell module
- Enumeration using PowerSploit’s PowerView module
- Enumeration with BloodHound

AS-REP roasting

Like Kerberoasting, AS-REP Roasting dumps user account hashes that have Kerberos pre-authentication disabled. Unlike Kerberoasting, these users do not need to be service accounts—the only requirement is that the “Do not require Kerberos preauthentication” flag (UF_DONT_REQUIRE_PREAUTH) is set on the user account.

During standard Kerberos authentication, the user’s hash encrypts a timestamp, which the Key Distribution Center (KDC) decrypts to verify the user’s identity. However, if pre-authentication is disabled, the KDC skips this verification step and returns an encrypted AS-REP blob without confirming the user’s identity. This blob can then be captured and cracked offline to recover the user’s password.

AS-REP Roasting in Two Phases
AS-REP Roasting involves two main steps: enumeration and exploitation. First, identify vulnerable user accounts, then capture and crack the retrieved AS-REP hashes offline.

Phase 1: Enumeration – Identifying Vulnerable Accounts
In this phase, you identify user accounts within Active Directory that have Kerberos pre-authentication disabled. Accounts without pre-authentication allow anyone on the network to request a Kerberos ticket (specifically an AS-REP) without first proving their identity. As a result, encrypted hashes of the account passwords become exposed and vulnerable to offline attacks.

Tools Used
Rubeus (Windows only)

A powerful Windows-based tool designed explicitly for Kerberos-related security testing and enumeration. Rubeus automatically identifies vulnerable accounts and retrieves encrypted AS-REP hashes.

Example Command: Rubeus.exe asreproast

This command scans Active Directory, identifies accounts with pre-authentication disabled, and retrieves hashes ready for offline cracking.

Impacket’s GetNPUsers.py (Linux/Windows)

Impacket provides a flexible Python script (GetNPUsers.py) to enumerate accounts in non-Windows environments. To test for the pre-authentication vulnerability, you must supply a users.txt file containing usernames.

Example Command: GetNPUsers.py tryhackme.loc/ -dc-ip 10.211.12.10 -usersfile users.txt -format hashcat -outputfile hashes.txt -no-pass

This command enumerates usernames listed in users.txt and collects AS-REP hashes for vulnerable accounts, saving them in hashes.txt for offline cracking.

We will go with the second approach since we don’t have access to an MS Windows machine on this network. We will use the AttackBox to carry out the first phase. Download the attached task file that has the usernames by pressing the Download Task Files button at the top of this task. To get the list of usernames on the AttackBox, the easiest way would be to start the terminal, run cat > users.txt, paste the usernames from the task file, and hit Ctrl + D. This will create the users.txt file for you on the AttackBox. Confirm that the file has already been created using cat users.txt. The two commands are shown below:


AttackBox Terminal
root@attackbox:~# cat > users.txt
Administrator
Guest
krbtgt
sshd
gerald.burgess
[...]
root@attackbox:~# cat users.txt 
Administrator
Guest
krbtgt
sshd
gerald.burgess
[...]
Secondly, we will run GetNPUsers  as shown in the terminal below:


```
impacket-GetNPUsers tryhackme.loc/ -dc-ip 10.211.12.10 -usersfile users-1747402923217.txt -format hashcat -outputfile hashes.txt -no-pass
```

![[Pasted image 20261201105207.png]]

This will dump a `hashes.txt` file.

### Phase 2: Exploitation – Cracking Password Hashes and Accessing the Network

Once encrypted hashes are obtained in the enumeration phase, the next step involves offline cracking. Recovering valid passwords allows authentication as compromised users, granting further access or privilege escalation within the targeted network.

### Tool Used

**[Hashcat](https://hashcat.net/hashcat/)** _(Cross-platform)_

Hashcat is a highly efficient, widely used tool for password cracking. For AS-REP hashes specifically, Hashcat uses cracking mode **18200**.

**Example Command:** `hashcat -m 18200 hashes.txt wordlist.txt`

Here’s what this command does:

- `-m 18200`: Specifies the AS-REP Kerberos hash cracking mode.
- `hashes.txt`: Contains collected hashes from vulnerable accounts.
- `wordlist.txt`: Your chosen dictionary of possible passwords.

Let’s run `hashcat` against the dumped `hashes.txt` file. We will use `rockyou.txt`, which can be found at `/usr/share/wordlists/rockyou.txt`. The command will take a couple of minutes to crack the password. The terminal output below shows that the password has been cracked.

![[Pasted image 20261201105421.png]]

**After Cracking:**

Upon successfully cracking hashes, valid plaintext passwords become available. You can now authenticate as these compromised users, request Kerberos tickets, or directly access other network resources.

## Mitigations

- Enforce Kerberos pre-authentication for all user accounts
- Strong, complex passwords slow down offline cracking
- Monitor anomalous AS-REP requests on the KDC

## Key Takeaways

- AS-REP Roasting is a low-noise, unauthenticated Kerberos attack
- Rubeus simplifies discovery on Windows; GetNPUsers.py offers manual control
- Success depends on password strength and proper pre-auth enforcement

## Manual Enumeration

This task will focus on manual enumeration using native CMD and PowerShell commands. This will include exploring token privileges, identifying domain and local users (including service accounts), analyzing logged-in sessions, and collecting valuable data from environment variables and the Windows Registry.

So, you’ve landed a shell on a Windows machine and want to discover the environment around you. For those more used to graphical applications, the command line may seem intimidating initially; however, once you learn the essential commands for your objectives, you will enjoy its versatility and power.

Imagine finding yourself in an unfamiliar office building at night; what would you do? With the mindset of a penetration tester (with proper written authorization), you will start your discovery journey. For instance, you might check the name of the office you landed in, look at other offices for nameplates, and check which doors are unlocked. Manual enumeration is the cyber-equivalent: you will check who **you** are, who else is around, and what doors (privileges) you have keys to.

In a way, you will play detective; you need to figure out where you are and what you can do. In this task, you will use built-in tools, CMD and PowerShell, to gather information as quietly as possible. Since you will be using built-in MS Windows tools, this tactic is known as living off the land (LOTL). Just like attackers, penetration testers often rely on native commands like `net` to enumerate users, groups, and configurations, often without triggering alarms. In this task, we will walk you through these native commands to map out the system and domain and fulfill our detective role.

## Who Am I?

The first question any attacker (or philosopher) would ask is: **“Who am I?”** On a box, that’s the `whoami` command. To follow along, use the Terminal on the AttackBox to `ssh` into the Workstation with the IP address `10.211.12.20`. We will use the following credentials:

- Username: `asrepuser1`
- Password: `qwerty123!`

Connecting over SSH is shown in the terminal below:


```shell-session
user@tryhackme:~# ssh asrepuser1@10.211.12.20
asrepuser1@10.211.12.20's password: 

Microsoft Windows [Version 10.0.17763.737]
(c) 2018 Microsoft Corporation. All rights reserved.

tryhackme\asrepuser1@WRK C:\Users\asrepuser1>
```

We just landed on a MS Windows Command Prompt. If your terminal shows `tryhackme\asrepuser1`, that’s the domain and username you are logged on with; `WRK` is the hostname. Now, go ahead and run:

Command Prompt

```shell-session
tryhackme\asrepuser1@WRK C:\> whoami
tryhackme\asrepuser1

tryhackme\asrepuser1@WRK C:\>
```

This command will output the current user’s username and domain, if applicable. In other words, if you see a domain name before the slash, you know that you are on a domain account, for example, `DomainName\DomainUser`. On the other hand, if you see a computer name, this would indicate a local user account, such as `ComputerName\LocalUser`.

To learn about the account’s groups and privileges, we can use `whoami /all`. This command will output a detailed page containing the account’s Security Identifier (SID), group memberships, and account privileges.

Command Prompt

```shell-session
tryhackme\asrepuser1@WRK C:\> whoami /all

USER INFORMATION
----------------

User Name            SID
==================== ============================================
tryhackme\asrepuser1 S-1-5-21-1966530601-3185510712-10604624-1641

GROUP INFORMATION
-----------------

Group Name                                 Type             SID          Attributes
========================================== ================ ============ ==================================================
Everyone                                   Well-known group S-1-1-0      Mandatory group, Enabled by default, Enabled group
BUILTIN\Users                              Alias            S-1-5-32-545 Mandatory group, Enabled by default, Enabled group
[...]

PRIVILEGES INFORMATION
----------------------

Privilege Name                Description                    State
============================= ============================== =======
SeChangeNotifyPrivilege       Bypass traverse checking       Enabled
SeIncreaseWorkingSetPrivilege Increase a process working set Enabled
[...]
```

This command returns a trove of information: your user SID, your group memberships, and the **privileges** your account has. By checking your group memberships, you can check whether you are in interesting groups, such as the local Administrators, Domain Users, or a special group, such as Backup Operators. If you are so lucky, you might land in an account belonging to the Domain Admins; however, this means the target is very insecurely configured. Either way, the group information provides much context to help you understand what your account can do.

For example, you might see things like **SeChangeNotifyPrivilege**, which all users have, and more interesting ones like **SeImpersonatePrivilege** or **SeAssignPrimaryTokenPrivilege** if you’re running under a service account or high-privilege context.

Why is this important? Some privileges can hold the _keys to the kingdom_. For instance, after authentication, `SeImpersonatePrivilege` lets your account impersonate other logged-in users. From an attacker’s perspective, this is huge. An account with `SeImpersonatePrivilege` can potentially trick the system into giving you a **SYSTEM** shell via token impersonation exploits. For instance, the “potato” attacks leverage `SeImpersonatePrivilege` or similar permissions to impersonate a token of a higher-privileged account.

### Privileges

Let’s list some high privileges that can be pivotal in planning your next steps. The most interesting privileges to check for are:

- **SeImpersonatePrivilege**: As mentioned already, this privilege allows a process to impersonate the security context of another user after authentication. The “potato” attack revolves around abusing this privilege.
- **SeAssignPrimaryTokenPrivilege**: This privilege permits a process to assign the primary token of another user to a new process. It is used in conjunction with the SeImpersonatePrivilege privilege.
- **SeBackupPrivilege**: This privilege lets users read any file on the system, ignoring file permissions. Consequently, attackers can use it to dump sensitive files like the SAM or SYSTEM hive.
- **SeRestorePrivilege**: This privilege grants the ability to write to any file or registry key without adhering to the set file permissions. Hence, it can be abused to overwrite critical system files or registry settings.
- **SeDebugPrivilege**: This privilege allows the account to attach a debugger to any process. As a result, the attacker can use this privilege to dump memory from LSASS and extract credentials or even inject malicious code into privileged processes.

In brief, `whoami /all` informs you of your current power, be it due to group memberships or due to privileges. It is essential to note your findings as this tells your starting point.

## System and Domain Information

Now that you have learned who you are, it is time to find out about the system you’re on. Some burning questions are: Is this machine part of an Active Directory domain? What is its hostname? What domain or workgroup is it in?

Let’s start with some basic commands. The following will help you learn about where you have “landed”:

- `hostname`
- `systeminfo` (requires administrator privileges)
- `set`

As the name implies, `hostname` prints the computer’s hostname. In many cases, the hostname can give you a hint about the role of the server. For instance, in many companies, it is not uncommon to see terms such as `dc` in the names of domain controllers and `pc` followed by digits as the names of computers joined to the domain.

On the other hand, `systeminfo` displays a wealth of computer information from the OS version to the installed hotfixes and passes through the domain or workgroup information. This information can be pretty valuable for penetration testers. Hint: You can filter the output using `systeminfo | findstr /B "OS"` to learn the OS name and version, while `systeminfo | findstr /B "Domain"` will return the name of the domain if it is part of an Active Directory.

Finally, we should not forget the information that can be discovered in environment variables. Just run `set`, and you will be presented with a non-trivial list of variables showing various information from the user’s home directory to the user's domain. You should note that the `USERDOMAIN` is set to the computer name unless the computer is joined to a domain. If you are on a PowerShell prompt, use `Get-ChildItem Env:` or simply `dir env:` instead of `set`.

## Enumerating Users and Groups with NET commands (CMD)

So far, you know who you are on the host and who is (or isn’t) part of a particular domain. Furthermore, you know that your account belongs to certain groups and has specific privileges. It is time to discover more information about the domain itself; it is time to enumerate users and groups.

`NET` is a suite of commands for viewing and managing networked resources, and they run on the good old command prompt. Being present on every MS Windows system makes mastering them extremely useful and wise. There is a high chance that using `NET` will spare you from setting up new tools to gather information about the users, computers, groups, and other domain information. Even advanced adversaries use these for reconnaissance because they blend in with regular admin activity. Running `NET HELP` shows you all the available commands.

![[Pasted image 20261201173104.png]]

In the examples below, we should note that although we can run these commands on Windows PowerShell, we are using the Command Prompt, `cmd.exe`; moreover, the account used is authenticated as a domain user.

### Domain Users

First, try listing all the users in the domain using `net user /domain`. An example output is shown below. The list of users is long, so we only show the first two lines.

![[Pasted image 20261201173150.png]]


It should be noted that using `net user` will query the computer for local accounts and list them, while `net user /domain` will query the domain controller for a list of domain user accounts. Because the latter will list every user account in the Active Directory, this can take quite a long time, depending on the company’s size. Furthermore, the list can help discover interesting targets such as `BackupAdmin`.

From here, getting more information about any user account would be easy using `net user <username> /domain`. This command will return the full name, account status (active or inactive), information about the password, group memberships, and last logon time. The output gives you a good idea about the target account permissions and whether they are being used. An example is shown in the terminal below:

![[Pasted image 20261201173245.png]]

### Domain Groups

Now that you have listed the domain user accounts and have more information about any account you choose, it is time to list all domain groups. The domain groups can be displayed using **`net group /domain`**:

![[Pasted image 20261201173334.png]]


The command above outputs every domain group; however, we omitted several lines to keep the output tidy. Some of the most interesting domain groups are:

- **Domain Admins** and **Administrators** can hold the keys to the whole Active Directory
- **Enterprise Admins** play a key role in a multi-domain forest
- **Server Operators** and **Backup Operators** are privileged built-in accounts that are worth inspecting
- Any group with “Admin” in its name (e.g., “SQL Admins”) could be worth targeting.

Generally, any group with “Admin” in its name is worth checking.

The Domain Controllers and Domain Computers contain machine accounts. We can discover the names of the computers on the domain by using `net group <Group Name> / domain`. For example, the `net group "Domain Computers" /domain` will return all the computer accounts that exist in the domain. Note that machine accounts end with `$`, for example `DESKTOP-ACCT05$`.

You can use the same syntax to list the members of any user group as well. For example, `net group "Domain Admins" /domain` will show you all the accounts that belong to the Domain Admins group.

If you want to check the local groups, you can list all the local groups using `net localgroup`. The terminal below shows an example output.

![[Pasted image 20261201173432.png]]


Furthermore, if you want to know the members of a specific local group, such as `Administrators`, you need to issue `net localgroup Administrators`. In the example output below, we can see that the `Domain Admins` belong to the local `Administrators` group, which is what you would expect

![[Pasted image 20261201173512.png]]

So far, we have listed the domain users and groups and managed to fetch information about any notable account. As mentioned, `net` can be used from the Command Prompt and the PowerShell window. For something exclusive to PowerShell, we will cover the ActiveDirectory module and PowerView in a later task.

## Logged-on Users and Sessions

Let’s return to our analogy of suddenly finding yourself in a dark office. One question you might ask is, “Who else is here?”

In computer system terms, we want to find out the users who logged on to a machine, for example, via Remote Desktop (RDP); moreover, some users might have open sessions, but the session is locked. In addition, there might be service accounts running scheduled tasks. All of this information gives us a better idea about the system we are in.

You can run `query user`, or `quser` for short, to list users logged on to a machine. The terminal below shows an example output.

Command Prompt

```shell-session
C:\> quser
 USERNAME              SESSIONNAME        ID  STATE   IDLE TIME  LOGON TIME
 strategos             console             1  Active          2  16/05/2025 13:28
 administrator         rdp-tcp#0           2  Active          4  16/05/2025 17:50
 administrator         rdp-tcp#1           3  Active          .  16/05/2025 20:32
```

You can learn that the administrator is logged in over RDP while another user is logged in on the physical console.

Noticing an account with administrator privileges logged on to a machine is a big find. Generally speaking, there is a high chance that we can find their credentials or tokens in memory. Consequently, an attacker would aim to dump LSASS to get their password hash or Kerberos ticket, for instance. Furthermore, the attacker can impersonate their session token provided their account has `SeImpersonatePrivilege`. In brief, a logged-on admin is a clue that attempting to steal a token or launch Mimikatz can lead to a great reward.

There are other useful commands to gather information about what’s happening on the system activity and who is using it. Note that the following two example commands require elevated privileges to run:

- `tasklist` displays a list of currently running processes. You can use `tasklist /V` for verbose task information.
- `net session` lists the SMB sessions between the computer and other computers on the network. It requires administrator privileges to run.

Command Prompt

```shell-session
administrator@WRK C:\> tasklist

Image Name                     PID Session Name        Session#    Mem Usage 
========================= ======== ================ =========== ============
System Idle Process              0 Services                   0          8 K
System                           4 Services                   0        160 K
Registry                        84 Services                   0     69,576 K
smss.exe                       272 Services                   0      1,200 K
csrss.exe                      372 Services                   0      5,144 K
wininit.exe                    448 Services                   0      6,740 K
csrss.exe                      456 Console                    1      4,668 K
winlogon.exe                   508 Console                    1     10,008 K
services.exe                   584 Services                   0      9,520 K
lsass.exe                      600 Services                   0     17,924 K
```

Now that we have learned who else is on the system, we can find users who have logged into the system at least once by checking the `C:\Users\` directory for individual users’ folders; every user that has logged on at least once has their home directory created.

## Identifying Service Accounts

Not all accounts are for human users; many are service accounts. Service accounts are local and domain accounts used by applications and services. They usually have privileges just enough to get the job done; however, this might still be high privileges in many cases. As you would expect, service accounts tend to have static passwords that are not likely to expire. If the service account of the backup application has an expired password, the backup will start failing; no one wants that.

### Search Using WMIC

We can use WMIC to gather information about Windows services, including the account for each service. If you run `wmic service get`, you will get plenty of information about each service; each service’s information is shown in one very long row. You might want to display specific rows, such as the service name and the associated account, using `wmic service get Name,StartName` as shown below. Please note that we need administrator privileges to run it.

Command Prompt

```shell-session
administrator@WRK C:\>  wmic service get Name,StartName
Name                                      StartName
AJRouter                                  NT AUTHORITY\LocalService     
ALG                                       NT AUTHORITY\LocalService     
AmazonSSMAgent                            LocalSystem
AppIDSvc                                  NT Authority\LocalService     
Appinfo                                   LocalSystem
AppMgmt                                   LocalSystem
AppReadiness                              LocalSystem
AppVClient                                LocalSystem
AppXSvc                                   LocalSystem
[...]
```

The `StartName` is the account under which the service runs. The standard accounts are: `LocalSystem`, `NT AUTHORITY\LocalService`, `NT AUTHORITY\NetworkService`, and `NT SERVICE\SomeServiceName` for those running as virtual service accounts. Occasionally, you might find a service with a domain account, `DomainName\username`. Such domain accounts are worth investigating as they might be reused elsewhere, or their password may not match the expected password complexity.

If you are using PowerShell, an equivalent of the `wmic service get Name,StartName` command is `Get-WmiObject Win32_Service | select Name, StartName`. The output should be similar to the one above. Similarly, this requires administrator privileges.

Windows PowerShell

```shell-session
PS C:\> Get-WmiObject Win32_Service | select Name, StartName 

Name                                     StartName
----                                     ---------
AJRouter                                 NT AUTHORITY\LocalService   
ALG                                      NT AUTHORITY\LocalService   
AmazonSSMAgent                           LocalSystem
AppIDSvc                                 NT Authority\LocalService   
Appinfo                                  LocalSystem
AppMgmt                                  LocalSystem
AppReadiness                             LocalSystem
AppVClient                               LocalSystem
[...]
```

Skimming through the list can reveal some interesting accounts you might not know.

### Search Using SC

In addition to `wmic`, we can enumerate services on a local machine using the `sc` command. SC is a command-line program that communicates with services and the Service Control Manager.

`sc query state= all` will return all services on a Windows system; however, it requires administrator privileges to run.

Command Prompt

```shell-session
administrator@WRK C:\> sc query state= all

SERVICE_NAME: AJRouter
DISPLAY_NAME: AllJoyn Router Service
        TYPE               : 20  WIN32_SHARE_PROCESS
        STATE              : 1  STOPPED
        WIN32_EXIT_CODE    : 1077  (0x435)
        SERVICE_EXIT_CODE  : 0  (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x0

SERVICE_NAME: ALG
DISPLAY_NAME: Application Layer Gateway Service
        TYPE               : 10  WIN32_OWN_PROCESS
        STATE              : 1  STOPPED
        WIN32_EXIT_CODE    : 1077  (0x435)
        SERVICE_EXIT_CODE  : 0  (0x0)
        CHECKPOINT         : 0x0
        WAIT_HINT          : 0x0
[...]
```

Alternatively, because it will return a very long list, you might want to filter out the output, for example, `sc query state= all | find "Keyword"`. Once you obtain the service name, you can use `sc qc <ServiceName>` to discover the service name. Note that you need the service name for `sc qc` to work.

Command Prompt

```shell-session
C:\>sc query state= all | find "DHCP"
SERVICE_NAME: DHCP

C:\>sc qc DHCP
[SC] QueryServiceConfig SUCCESS

SERVICE_NAME: DHCP
        TYPE               : 20  WIN32_SHARE_PROCESS
        START_TYPE         : 2   AUTO_START
        ERROR_CONTROL      : 1   NORMAL
        BINARY_PATH_NAME   : C:\Windows\system32\svchost.exe -k LocalServiceNetworkRestricted -p
        LOAD_ORDER_GROUP   : TDI
        TAG                : 0
        DISPLAY_NAME       : DHCP Client
        DEPENDENCIES       : NSI
                           : Afd
        SERVICE_START_NAME : NT Authority\LocalService
```

As you can see, the `SERVICE_START_NAME` reveals the name of the service account that started the `DHCP` service.

## Watching the Environment and Registry

The last point in this task covers persistent system configuration, particularly environment variables and the Windows Registry.

We’ve already visited the amount of information available to us via the `set` command. From the attacker’s perspective, the environment variables, such as `JAVA_HOME`, reveal hints about installed software, applications, and development tools.

The Windows Registry can hold a myriad of information about the system’s activities. However, it is enormous and unrealistic to go through all its keys and values. We will mention a few points that might be worth checking.

### Saved Auto-Logon Credentials

After booting, servers and systems are locked until a user manually enters the login credentials. In the case of a misconfigured or testing system, the credentials for auto-logon might be saved. If this is the case, they can be found under `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`. You might want to check `DefaultPassword` if saved and `AutoAdminLogon` if set to 1. You can search for the value you want using `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v keyword` the following:

Command Prompt

```shell-session
C:\> reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v DefaultUsername

HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon
    DefaultUsername    REG_SZ    Strategos
```

If saved, the password will be in plaintext.

Another interesting Registry location is `HKLM\Security\Cache`; however, this one requires administrator access; moreover, the credentials will be hashed and require cracking.

### Installed Applications

You can run `reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` to quickly get a list of installed applications. This list can be handy, especially if you find a server with known default credentials. In this approach, we assume that you have command-line access and don’t have access to the Control Panel.

Command Prompt

```shell-session
tryhackme\asrepuser1@WRK C:\> reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall

HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\AddressBook
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\Connection Manager
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\DirectDrawEx
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\DXM_Runtime
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\Fontcore
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\IE40
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\IE4Data
```

### Searching the Registry

There are many other things that you might discover from the register. We end the registry section with the following command to search the registry for a specific keyword. For example, to search the registry for `password`, you can use:

`reg query HKLM /f "password" /t REG_SZ /s`

## Scheduled Tasks

One more thing to consider before finishing this part is the scheduled tasks. You can list all scheduled tasks using `schtasks /query`. On a side note, you can use `schtasks` to create a new scheduled task using `/create` or run an existing scheduled task with `/run`



## Enumeration with bloodhound

BloodHound remains the most potent tool for Active Directory (AD) enumeration, revolutionising the field since its release in 2016. Initially developed by SpecterOps, it introduced a graph-based perspective to AD security — a fundamental shift that has since been embraced by attackers and defenders alike.

A Brief History
For years, red teamers -and, unfortunately, attackers- had the advantage of visibility into complex AD relationships. BloodHound’s introduction changed everything by enabling security professionals to map permissions, group memberships, and trust relationships in a graph rather than relying on isolated lists.

A now-famous phrase best captures this shift:

“Defenders think in lists. Attackers think in graphs.” — John Lambert.

Defenders traditionally worked with static lists, like a list of Domain Admins or servers. In contrast, attackers exploited the hidden relationships between users, groups, and computers — relationships that only became visible through graph analysis.

Microsoft recognised the tool’s effectiveness, ultimately integrating similar graph-based methodologies into Defender for Identity.

The Two-Stage Attack Model
BloodHound empowered a new two-stage approach to attacking Active Directory environments:

Stage 1: Enumeration

Attackers deploy data collectors (like SharpHound or BloodHound-python) to gather information about the AD structure, including user sessions, group memberships, access control lists (ACLs), and delegation settings. Even if detected early by the blue team, attackers now possess enough offline data to build a complete attack graph.

Stage 2: Targeted Attack

Using BloodHound offline, attackers identify precise, efficient paths to their goals (e.g., obtaining Domain Admin privileges). When they re-enter the environment, they can move laterally and escalate privileges within minutes, often faster than the blue team can respond to the first alert.

This ability to plan attacks offline based on detailed relationship mapping made BloodHound an indispensable tool for offence and proactive defence.

Evolution and Modern Capabilities
Azure support: BloodHound now includes AzureHound, which allows the enumeration of Azure Entra ID environments and traditional on-prem AD.
New attack primitives: Updates have added detection of attack paths involving techniques like Resource-Based Constrained Delegation (RBCD) through primitives such as AddAllowedToAct and AllowedToAct.
Advanced analysis algorithms: Techniques like the Butterfly algorithm offer improved risk scoring and prioritisation, enabling users to understand the impact of relationships and vulnerabilities better.
These enhancements allow BloodHound to tackle even larger, hybrid (cloud/on-prem) environments with much greater efficiency and depth.

Defender’s Perspective
Today, defenders leverage BloodHound (and BloodHound Enterprise) to proactively identify misconfigurations, excessive privileges, and risky access pathways before attackers can exploit them.

By continuously mapping and monitoring AD relationships, defenders can harden their environments against standard and advanced attack techniques, making BloodHound a tool for both attack and defense.

Data Collection
You’ll often hear users mention SharpHound and BloodHound-python interchangeably. However, it’s important to note that they’re not the same. SharpHound is specifically the data collection component of BloodHound. It gathers Active Directory (AD) information, which BloodHound then visualises in attack graphs. Therefore, understanding SharpHound’s capabilities is crucial before we analyse graphs in BloodHound.

Understanding SharpHound
SharpHound is the official BloodHound data collector, written in C#. It enumerates key AD elements such as:

Group memberships
Session data
Access Control Lists (ACLs)
Domain trusts
Privileged relationships (like local administrator rights)
Types of SharpHound Collectors
SharpHound.exe: This is a Windows executable designed for standard enumeration on domain-joined Windows machines. Due to its versatility and robust functionality, it is currently the recommended method.
AzureHound.ps1: A PowerShell script focused specifically on Azure Entra ID environments. It enables enumerating cloud-specific configurations and identities seamlessly into hybrid AD scenarios.
SharpHound.ps1 (Deprecated): Previously a PowerShell variant used for stealth operations, it is particularly useful for loading scripts directly into memory to avoid antivirus detection. However, recent releases have discontinued support, favouring the executable and Python-based approaches.
BloodHound.py (Python Collector)
Beyond SharpHound, there’s also the Python-based collector known as BloodHound.py. Ideal for Linux-based systems or environments where Python is preferred, BloodHound.py can enumerate AD domains without requiring Windows-specific tooling. It supports authentication through credentials, NTLM hashes, or Kerberos tickets, and outputs JSON or compressed ZIP files compatible with BloodHound’s GUI.

Note: Your BloodHound and SharpHound versions must match for the best results. Updates to BloodHound usually mean older SharpHound results cannot be ingested. Additionally, while BloodHound.py is widely used for Linux-based environments, the BloodHound development team does not officially support it.

Executing SharpHound
When conducting an assessment on Windows, we can run SharpHound on a domain-joined Windows machine; however, please note that the binary can be blocked by Windows Defender. You can run it on the Windows command line, as shown below.



```
C:\> .\SharpHound.exe --CollectionMethods All --Domain tryhackme.loc --ExcludeDCs
```

Parameters explained:

--CollectionMethods All: Specifies that all data collection methods should be used
--Domain tryhackme.loc: Targets the specified domain for data collection
--ExcludeDCs: Excludes domain controllers from the collection process to reduce detection risk
Using BloodHound.py
You can use a Linux system if you don’t have access to a domain-joined Windows machine. In this case, we will be running the bloodhound-python. The command is shown in the terminal below:

```
bloodhound-python -u asrepuser1 -p qwerty123! -d tryhackme.loc -ns 10.211.12.10 -c All --zip
```

![[Pasted image 20261202120112.png]]


**Parameters explained:**

- **`-u username`**: Specifies the username for authentication
- **`-p password`**: Specifies the password for authentication
- **`-d tryhackme.loc`**: Targets the specified domain for data collection
- **`-ns`**: Specifies the IP address of a DNS server
- **`-c All`**: Uses all available collection methods
- **`--zip`**: Compresses the output into a ZIP archive for easy import into BloodHound

Notice that the last line tells us the compressed file’s name containing our output. In the next step, we will log in at BloodHound-CE to import and ingest this `zip` file.

### Operational Security Considerations

When conducting assessments, be aware that data collection tools like **SharpHound** and **BloodHound.py** may trigger security alerts. To minimise detection:

- Use the **`--ExcludeDCs`** flag to avoid querying domain controllers
- Employ stealthier collection methods, such as **`DCOnly`**, to limit interactions with sensitive systems
- Run collectors from systems with appropriate antivirus exclusions or non-domain-joined machines using the `runas` command with the `/netonly` flag to authenticate without joining the domain

Please always make sure you have proper authorisation before conducting such activities.

## Accessing BloodHound-CE

BloodHound-CE now runs as a web application, typically hosted on a different machine. To access it:

1. Open a browser on your AttackBox or host machine
2. Navigate to the BloodHound-CE server’s IP and port (we already set this up on `http://10.211.12.100:8080`).
3. Log in using the credentials:

        username:admin
        password:admin



## Importing Collection Data

After logging in and ensuring you have generated a ZIP file for ingestion (for example, by running SharpHound or bloodhound-python with the `--zip` flag), follow these steps:

1. Go to the **Administration** tab in the left-hand navigation menu
2. Scroll to the **File Ingest** section
3. Upload your ZIP file directly through the browser


![[Pasted image 20261202113243.png]]


## Exploring BloodHound Data

Click on the **Explore** tab to view the visual Active Directory graph.

- **Nodes**: Represent users, computers, groups, etc.
- **Edges**: Represent relationships and permissions between nodes.


![Nodes and edges](https://cdn-images.tryhackme.com/user-uploads/6808d44047ac5684351c94da/room-content/6808d44047ac5684351c94da-1747504454168.png)


## Searching for Nodes

1. Use the search bar at the top to find the ASREPUSER1 user account
2. Click the node to view its properties

![The nodes where you can click on any of them to view its properties](https://cdn-images.tryhackme.com/user-uploads/6808d44047ac5684351c94da/room-content/6808d44047ac5684351c94da-1747504454345.png)

## Node Information Breakdown

- **Object information** – summary details of the object, such as name, type, and domain
- **Sessions** – active logon sessions associated with the object
- **Member of** – AD groups the object belongs to
- **Local admin privileges** – machines where the object has local administrator rights
- **Execution privileges** – rights such as RDP or equivalent permissions
- **Outbound object control** – rights the object has over other objects
- **Inbound object control** – rights other objects have over this object

Click the number next to a section to expand it.

## Using Built-in Queries

To use BloodHound’s built-in queries:

1. Click **Cypher** in the top menu
2. Click the **folder icon** to browse prebuilt queries (e.g., “All Domain Admins”)

![[Pasted image 20261202114531.png]]


Built-in queries

## Attack Path Discovery

1. Click the **Pathfinding** button in the top bar
2. Set `EMPANADAL0V3R` as the **Start Node**
3. Set a target (e.g., `Tier 1 ADMINS`) as the **End Node**
4. Run the search with the desired edge filters

If a path exists, BloodHound will map it out visually. If not, it may be due to missing or incomplete data.

## Benefits and Limitations

The benefits of BloodHound-CE are its web-based interface, clear attack path visualisations, and deep insight into AD relationships. However, it should be noted that SharpHound collection is noisy and can trigger AV/EDR alerts.

In brief, BloodHound-CE is an essential tool for penetration testers. It visualises AD relationships and helps uncover privilege escalation paths. Get hands-on to build familiarity.



## Enumeration with PowerShell's ActiveDirectory  and PowerView Modules



