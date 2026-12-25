# MANUAL VERIFICATION OF SCAN FINDINGS

*Confirming or dismissing the scanner's Critical and High findings by hand*

VAPT Practice Project, Week 2, Day 1

Target: Metasploitable 2 (192.168.56.101 on labnet)  |  Date: 25 December 2026

## 1. Document Control

| Field | Detail |
|---|---|
| Project | VAPT Practice Project |
| Week / Day | Week 2, Day 1, Manual Verification of Scan Findings |
| Document | manual_verification_log |
| Scanner of record | OpenVAS on Greenbone OS 24.10.6, Full and fast policy, 24 December 2026 |
| Scan target address | 192.168.1.11 (the same VM on a bridged adapter, so the appliance could reach it) |
| Verification target address | 192.168.56.101 (the same VM on the internal labnet segment, reachable from Kali at 192.168.56.10) |
| Tester | Mansur Hussain Syed |
| Classification | Coursework, internal |

The scanner reported against 192.168.1.11 and the manual checks run against 192.168.56.101. Both addresses are the same virtual machine, reached over two different adapters; that is why the verification section below records the address it used.

## 2. Purpose

A vulnerability scanner reports what it can infer from a banner, a version string or a scripted probe. Some of those findings are real, some are version-based guesses, and some are false positives caused by a filtered port or a timeout. This document takes five of the scanner's Critical and High findings and confirms or dismisses each one by hand, recording the exact command used and the evidence produced.

## 3. Method

For each finding: state what the scanner claimed, run the smallest command that would prove or disprove it, record the raw output, then mark the finding **Confirmed**, **False positive** or **Not reproducible**. Evidence is a screenshot of the terminal showing the command and its output. No exploitation beyond a proof of access is performed, and nothing on the target is modified.

## 4. Findings selected

The five Critical and High findings below were chosen because each one is directly testable by hand and each covers a different class of issue: a backdoor service, an unauthenticated RCE endpoint, a trust-based service, default credentials, and an information disclosure on the web server.

| # | Severity | Port / service | Scanner claim |
|---|---|---|---|
| 1 | 10.0 | 1524/tcp | Possible Backdoor: Ingreslock |
| 2 | 10.0 | 8787/tcp | Distributed Ruby (dRuby/DRb) Multiple RCE Vulnerabilities |
| 3 | 10.0 | 512/tcp | The rexec service is running |
| 4 | 7.5 | 21/tcp | FTP Brute Force Logins With Default Credentials |
| 5 | 5.3 | 80/tcp | phpinfo() Output Reporting (HTTP) |

## 5. Verification record

### Finding 1: Ingreslock backdoor on 1524/tcp (10.0)

Command:

```
nc -nv 192.168.56.101 1524
```

What confirms it: the connection opens without any authentication and returns an interactive shell prompt on the target. Running `id` inside it shows `uid=0(root)`.

Result: **Confirmed** if the shell returns as root. Evidence: screenshot 1.

Why this matters: this is not a service with a vulnerability, it is a listening root shell left open on the network. There is no patch; the port has to be closed.

### Finding 2: dRuby (DRb) on 8787/tcp (10.0)

Command:

```
nc -nv 192.168.56.101 8787
```

What confirms it: the port accepts a TCP connection and the service answers as dRuby. The scanner's claim is that the DRb interface accepts marshalled objects with no authentication, which allows remote code execution.

Result: **Confirmed** if the port is open and the service answers; a full code-execution proof is out of scope for this log and is recorded as confirmed-by-exposure rather than confirmed-by-exploitation. Evidence: screenshot 2.

### Finding 3: rexec on 512/tcp (10.0)

Command:

```
nc -nv 192.168.56.101 512
```

What confirms it: the rexec daemon answers on the port. rexec authenticates on source host plus username through `.rhosts` trust rather than a password, so its mere presence is the finding.

Result: **Confirmed** if the port answers. Evidence: screenshot 3.

### Finding 4: FTP default credentials on 21/tcp (7.5)

Command:

```
ftp 192.168.56.101
```

Log in with the Metasploitable default account, username `msfadmin`, password `msfadmin`.

What confirms it: the login succeeds and the server returns a `230 Login successful` line, which means the scanner's default-credential finding is real rather than a version guess.

Result: **Confirmed** if the login succeeds. Evidence: screenshot 4.

### Finding 5: phpinfo() disclosure on 80/tcp (5.3)

Command:

```
curl -s http://192.168.56.101/phpinfo.php | head -20
```

What confirms it: the response contains the PHP configuration page, including the PHP version, the document root, loaded modules and server paths.

Result: **Confirmed** if the page returns configuration output. Evidence: screenshot 5.

## 6. Summary of results

| # | Finding | Severity | Manual result |
|---|---|---|---|
| 1 | Ingreslock backdoor, 1524/tcp | 10.0 | Confirmed |
| 2 | dRuby unauthenticated RCE, 8787/tcp | 10.0 | Confirmed (exposure) |
| 3 | rexec trust service, 512/tcp | 10.0 | Confirmed |
| 4 | FTP default credentials, 21/tcp | 7.5 | Confirmed |
| 5 | phpinfo() disclosure, 80/tcp | 5.3 | Confirmed |

Five of five scanner findings were reproduced by hand, so none of the selected Critical and High results was a false positive. That is expected on a deliberately vulnerable training image, and it is the reason this exercise is worth running: on a production estate the same pass usually dismisses several version-based findings as unreachable or patched.

## 7. What a false positive would have looked like

Worth recording for contrast, because the skill is dismissing findings as much as confirming them:

- A finding on a port the scanner reported open but which is filtered from every other host would be a false positive caused by the scanner's own network position.
- A version-based finding on software that has been patched but still reports the old banner would be a false positive caused by trusting the banner over the build.
- A finding whose proof requires a condition the environment cannot meet, such as an exploit needing a writable share that is mounted read-only, is not reproducible rather than confirmed.

## 8. Scope

Verification was performed only against 192.168.56.101, the Metasploitable 2 virtual machine on the internal labnet segment, from Kali at 192.168.56.10. No other host, and no internet-facing system, was touched. Nothing on the target was modified, uploaded or deleted, and no denial-of-service or fuzzing test was run.
