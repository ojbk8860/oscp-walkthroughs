# Internal
- Platform: THM
- OS: Windows
- Difficulty: Medium
- Tags: AD, Kerberoasting, BloodHound
- Target IP: 10.48.160.83

> Disclaimer: This writeup is for educational purposes only. All testing was performed on an authorized lab environment.

## Summary
One sentence attack chain: Enumerate valid users via Kerbrute → Kerberoast → crack hash → obtain shell → find path to domain admin.

## Recon
### Nmap
```└─$ nmap -p22,80 -T4 -Pn  -sT  $IP -sCV --min-rate 4000
Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-26 17:46 +0800
Nmap scan report for 10.48.160.83
Host is up (0.099s latency).

PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.6p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   2048 6e:fa:ef:be:f6:5f:98:b9:59:7b:f7:8e:b9:c5:62:1e (RSA)
|   256 ed:64:ed:33:e5:c9:30:58:ba:23:04:0d:14:eb:30:e9 (ECDSA)
|_  256 b0:7f:7f:7b:52:62:62:2a:60:d4:3d:36:fa:89:ee:ff (ED25519)
80/tcp open  http    Apache httpd 2.4.29 ((Ubuntu))
|_http-server-header: Apache/2.4.29 (Ubuntu)
|_http-title: Apache2 Ubuntu Default Page: It works
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 10.36 seconds

```

![homepage screenshot](./assets/homepage.png)






