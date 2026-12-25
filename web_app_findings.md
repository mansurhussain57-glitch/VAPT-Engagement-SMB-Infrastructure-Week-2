# Web Application Testing - Nikto & Directory Brute Force
## VAPT Engagement - SMB Infrastructure (Cynaris Internship, Week 2 Day 2)

**Analyst:** Mansur Hussain Syed
**Date:** 25 December 2026
**Target:** 192.168.56.101 (Metasploitable 2), Apache 2.2.8 / PHP 5.2.4 / MySQL 5.0.51a
**Attacker host:** Kali Linux 2026.2, 192.168.56.10
**Network:** VirtualBox internal network "labnet", isolated, no internet route
**Scope:** Web service on TCP 80 of the single lab target only. No other hosts, no external systems.
**Authorisation:** Graded lab exercise, own VMs, internal network only.

---

## 1. Objective

Run nikto and gobuster/dirb against the in-scope web application, check admin interfaces for default credentials, and document every exposed path, misconfiguration and credential weakness found.

## 2. Tools and versions

| Tool | Version | Purpose |
|---|---|---|
| Nikto | 2.6.1 | Web server vulnerability and misconfiguration scan |
| Gobuster | 3.x (directory mode) | Directory and file brute force |
| mysql client | MariaDB client, `--skip-ssl` | Verification of database default credentials |
| Wordlist | `/usr/share/wordlists/dirb/common.txt` | 4,613 directory names |

## 3. Connectivity baseline

The target was first confirmed reachable before testing so that a network fault would not be misread as a web fault.

```
$ ping -c 3 192.168.56.101
3 packets transmitted, 3 received, 0% packet loss
$ curl -I http://192.168.56.101
HTTP/1.1 200 OK  (Apache page served)
```

Both VMs sit on the same internal segment; Kali carries 192.168.56.10/24 on eth0 and the target 192.168.56.101/24.

## 4. Nikto results

Command:

```
nikto -h http://192.168.56.101
```

Result summary: **8,235 requests, 0 errors, 31 items reported, 53 seconds.**

Selected findings, highest risk first:

| # | Finding | Path | Risk |
|---|---|---|---|
| 1 | phpMyAdmin directory exposed; MySQL administration reachable over HTTP | `/phpMyAdmin/` | High |
| 2 | phpMyAdmin test script executes `phpinfo()`, leaking full system and PHP configuration | `/phpinfo.php` | High |
| 3 | Directory indexing enabled, file listing browsable | `/test/` | Medium |
| 4 | Apache default documentation file present (information disclosure) | `/icons/README` | Low |
| 5 | `X-Frame-Options` header deprecated and replaced by CSP `frame-ancestors` | server-wide header | Low |
| 6 | `X-Content-Type-Options` header missing, MIME sniffing possible | server-wide header | Low |
| 7 | phpMyAdmin and MySQL should be protected or limited to authorised hosts | `/phpMyAdmin/`, MySQL 3306 | High |

Full nikto output is captured in `nikto_scan.png` (evidence E1).

## 5. Directory brute-force results

Command:

```
gobuster dir -u http://192.168.56.101 -w /usr/share/wordlists/dirb/common.txt
```

Result: **4,613 paths tested, 12 discovered.**

| Path | Status | Size | Note |
|---|---|---|---|
| `/.htaccess` | 403 | 296 | Exists but access denied |
| `/.htpasswd` | 403 | 296 | Credential file present, denied |
| `/.hta` | 403 | 291 | Exists, denied |
| `/cgi-bin/` | 301 | 295 | CGI directory, redirect to `/cgi-bin/` |
| `/dav/` | 301 | 319 | WebDAV enabled |
| `/index` | 200 | 891 | Static page |
| `/index.php` | 200 | 891 | PHP entry point |
| `/phpMyAdmin/` | 301 | 326 | Redirect into phpMyAdmin |
| `/phpinfo.php` | 200 | 48011 | Live phpinfo disclosure |
| `/server-status` | 403 | 300 | Apache status page present, denied |
| `/test/` | 301 | 320 | Redirect to browsable listing |
| `/twiki/` | 301 | 321 | TWiki wiki application |

Screenshot: `gobuster_scan.png` (evidence E2).

## 6. Default credentials on admin interfaces

The card requires default credentials to be tested on administrative pages. Two interfaces were in scope: phpMyAdmin over HTTP and the MySQL service on TCP 3306.

**phpMyAdmin:** login page loads, but the login form is non-functional on this image because the PHP `mcrypt` extension is missing. Credential testing through the web form was therefore not possible, and the finding was proven at the service level instead.

**MySQL (TCP 3306):**

```
$ mysql -h 192.168.56.101 -u root --skip-ssl -e "show databases;"
+--------------------+
| Database           |
+--------------------+
| information_schema |
| dvwa               |
| metasploit         |
| mysql              |
| owasp10            |
| tikiwiki           |
| tikiwiki195        |
+--------------------+
```

The `root` account accepted the connection with **no password** and full read access to every database, including the `dvwa` and `owasp10` deliberately vulnerable applications and the `mysql` grant tables. This is a critical default-credential finding: the database is fully compromised without any authentication.

Note on the TLS error: the first attempt returned `ERROR 2026 (HY000): TLS/SSL error: wrong version number`, because MySQL 5.0 on the target does not support the TLS handshake the modern client attempts. Adding `--skip-ssl` completed the connection and confirmed the missing password rather than a connection fault.

Evidence: `mysql_default_creds.png` (E3).

## 7. Risk summary

| ID | Finding | CVSS-style rating | Impact |
|---|---|---|---|
| F1 | MySQL root with empty password | Critical | Full database read/write; credential and application data exposure |
| F2 | phpMyAdmin exposed to the network | High | Administrative console reachable by anyone on the segment |
| F3 | phpinfo.php disclosure | High | Version, paths and configuration leak, eases targeted exploitation |
| F4 | Directory indexing on /test/ | Medium | Unintended file disclosure |
| F5 | WebDAV enabled at /dav/ | Medium | File upload path, potential web shell delivery |
| F6 | TWiki exposed at /twiki/ | Medium | Additional application attack surface |
| F7 | Apache default files and missing security headers | Low | Fingerprinting and clickjacking/MIME-sniffing exposure |

## 8. Remediation

1. Set a strong password on the MySQL `root` account and remove anonymous accounts; bind MySQL to localhost only.
2. Restrict `/phpMyAdmin/` to localhost or a management VLAN, and keep it patched.
3. Delete `phpinfo.php` and any test scripts from production web roots.
4. Disable directory indexing (`Options -Indexes`) and remove sample/test directories.
5. Disable WebDAV unless it is a required business function; if required, enforce authentication and upload restrictions.
6. Remove Apache default files (`/icons/`, manual pages) and add `X-Content-Type-Options: nosniff` and a CSP with `frame-ancestors`.
7. Patch the stack: Apache 2.2.8, PHP 5.2.4 and MySQL 5.0.51a are all end-of-life.

## 9. Evidence index

| Ref | File | Shows |
|---|---|---|
| E1 | `nikto_scan.png` | nikto 2.6.1 completing, 31 items, 8,235 requests, 0 errors |
| E2 | `gobuster_scan.png` | gobuster directory mode, 12 paths, 4,613 tested |
| E3 | `mysql_default_creds.png` | root login with no password, database list returned |

## 10. Scope and ethics statement

All testing was performed against a deliberately vulnerable virtual machine that I own, on an isolated internal VirtualBox network with no route to the internet. No external host, domain or third-party system was touched. Findings are documented for the graded Week 2 exercise only.
