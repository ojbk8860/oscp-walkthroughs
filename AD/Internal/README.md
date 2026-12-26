# Internal
- Platform: THM
- OS: Windows
- Difficulty: Medium
- Tags: AD, Kerberoasting, BloodHound
- Target IP: 10.10.x.x

> Disclaimer: This writeup is for educational purposes only. All testing was performed on an authorized lab environment.

## Summary
One sentence attack chain: Enumerate valid users via Kerbrute → Kerberoast → crack hash → obtain shell → find path to domain admin.

## Recon
```bash
nmap -sV -sC -oN scan.txt 10.10.x.x
