# Attacktive Directory
- Platform:  HACKSMARTER
- Link: https://www.hacksmarter.org/courses/7ee340aa-68ab-47da-b529-1590a71df378/take/32---enumeration
- OS: 
- Tags: AD

Disclaimer: This writeup is for my personal learning record only. Please kindly forgive any mistaken content. If there is any infringement, please contact me immediately and I will remove it.


DOMAIN=hack.smarter
IP=10.1.237.141
USER=
PASS=

## Enumeration 

#### Found writable share 

```
nxc smb $IP -u '' -p '' --shares                                                      
SMB         10.1.237.141    445    DC01             [*] Windows Server 2022 Build 20348 x64 (name:DC01) (domain:hack.smarter) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.1.237.141    445    DC01             [+] hack.smarter\: 
SMB         10.1.237.141    445    DC01             [*] Enumerated shares
SMB         10.1.237.141    445    DC01             Share           Permissions     Remark
SMB         10.1.237.141    445    DC01             -----           -----------     ------
SMB         10.1.237.141    445    DC01             ADMIN$                          Remote Admin
SMB         10.1.237.141    445    DC01             C$                              Default share
SMB         10.1.237.141    445    DC01             IPC$                            Remote IPC
SMB         10.1.237.141    445    DC01             NETLOGON                        Logon server share 
SMB         10.1.237.141    445    DC01             Share           READ,WRITE      
SMB         10.1.237.141    445    DC01             SYSVOL                          Logon server share 

```

#### Responder Poison, put malicious link and listening

```
bob.ross::HACK:6bbb4b7dd671264e:AFB47F1C99C04F99F1D6EC38FC425CC4:010100000000000000B51B5CD997DD0120A95827230C361700000000020008004D004B004F004A0001001E00570049004E002D0032005900530034004100520045003000440038004F0004003400570049004E002D0032005900530034004100520045003000440038004F002E004D004B004F004A002E004C004F00430041004C00030014004D004B004F004A002E004C004F00430041004C00050014004D004B004F004A002E004C004F00430041004C000700080000B51B5CD997DD010600040002000000080030003000000000000000010000000020000080995B5BFCA5A8A7DF6DE9C630F44682E4E0EA5C1C77C6EC26C333677BCCDA790A001000000000000000000000000000000000000900260063006900660073002F00310030002E003200300030002E003100340038002E003200310030000000000000000000
```


## Initial Access 

## Post Exploitation 
## Privilege Escalation 

## Flags  

**Try youself**
## Takeaway 


## References