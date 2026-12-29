# Attacktive Directory
- Platform:  THM
- Link: [https://www.hacksmarter.org/courses/f618f837-3060-40a3-81cf-31beeaadf37a/take](https://tryhackme.com/room/resetui)
- OS:  
- Tags: AD

Disclaimer: This writeup is for my personal learning record only. Please kindly forgive any mistaken content. If there is any infringement, please contact me immediately and I will remove it.


DOMAIN=thm.corp
IP=10.113.181.188
USER=
PASS=

## Enumeration 

### Basic Nmap

```
nmap -p53,464,593,3268,49671,49675,49694,49700 -sCV  -Pn  -sT  $IP -T4 --min-rate 4000
Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-29 17:00 +0800
Nmap scan report for 10.113.181.188
Host is up (0.21s latency).

PORT      STATE SERVICE    VERSION
53/tcp    open  domain     Simple DNS Plus
464/tcp   open  kpasswd5?
593/tcp   open  ncacn_http Microsoft Windows RPC over HTTP 1.0
3268/tcp  open  ldap       Microsoft Windows Active Directory LDAP (Domain: thm.corp, Site: Default-First-Site-Name)
49671/tcp open  ncacn_http Microsoft Windows RPC over HTTP 1.0
49675/tcp open  msrpc      Microsoft Windows RPC
49694/tcp open  msrpc      Microsoft Windows RPC
49700/tcp open  msrpc      Microsoft Windows RPC
Service Info: Host: HAYSTACK; OS: Windows; CPE: cpe:/o:microsoft:windows

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 69.93 seconds

```

### First **breakthrough**

```
nxc smb $IP -u 'guest' -p '' --shares 
SMB         10.113.181.188  445    HAYSTACK         [*] Windows 10 / Server 2019 Build 17763 x64 (name:HAYSTACK) (domain:thm.corp) (signing:True) (SMBv1:None) (Null Auth:True)                                                                                                                                         
SMB         10.113.181.188  445    HAYSTACK         [+] thm.corp\guest: 
SMB         10.113.181.188  445    HAYSTACK         [-] Provided Neo4J credentials (neo4j:bloodhoundcommunityedition) are not valid.
SMB         10.113.181.188  445    HAYSTACK         [*] Enumerated shares
SMB         10.113.181.188  445    HAYSTACK         Share           Permissions     Remark
SMB         10.113.181.188  445    HAYSTACK         -----           -----------     ------
SMB         10.113.181.188  445    HAYSTACK         ADMIN$                          Remote Admin
SMB         10.113.181.188  445    HAYSTACK         C$                              Default share
SMB         10.113.181.188  445    HAYSTACK         Data            `READ,WRITE`      
SMB         10.113.181.188  445    HAYSTACK         IPC$            READ            Remote IPC
SMB         10.113.181.188  445    HAYSTACK         NETLOGON                        Logon server share 
SMB         10.113.181.188  445    HAYSTACK         SYSVOL                          Logon server share 

```

### responder poison



## Initial Access 
## Privilege Escalation 
## Post Exploitation 
## Flags 
## Summary 
## References