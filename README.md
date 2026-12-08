# NetGuard: Hardening & Testing an Ubuntu Server Lab

I built this lab to practice locking down and securing Linux server. I ran an Ubuntu Server VM on Hyper-V (using the Default Switch) and tested it from my Windows laptop using SSH, Nmap, and Wireshark.

## What I Was Trying to Do
see how exposed the server looked at first, harden it step by step, and test afterward to verify what actually changed.

## My Setup
* **Server:** Ubuntu Server VM in Hyper-V on the Default Switch (`172.21.197.238`, user `ubuntu`)
* **Testing & Analysis:** Windows PowerShell for SSH, WSL/Nmap for port scans, Wireshark (`vEthernet (Default Switch)`) for packet captures, plus Nginx and Lynis on the VM.
* **Safety Net:** Hyper-V checkpoints before big changes (`01-fresh-install`, `02-before-hardening`, `03-firewall`, `04-ssh-hardened`, `05-fail2ban`) so I could roll back if I locked myself out or to revert a VM to a known good state.

## 1. Checking the "Before" Picture
* **What I did:** Installed Nginx and Lynis on the server, saved a baseline Lynis report (`lynis-before.txt`), and ran an Nmap scan (`nmap-before.txt`) on ports `22, 80, 443, 3306, 8080`.
* **Why:** I wanted a real service (Nginx) running and a baseline score/scan before touching anything.
* **What happened:** Ports `22` (SSH) and `80` (HTTP) came back open, the other checked ports were closed, and my starting Lynis hardening index was **63**.

## 2. Updates & Turning On UFW
* **What I did:** Updated packages, set up `unattended-upgrades`, and configured UFW to deny incoming traffic by default, allow outgoing traffic, allow `OpenSSH` and `80/tcp`, and then turned UFW on.
* **Why:** Patch known bugs automatically and stop random traffic from reaching ports I don't need open. Allowed SSH first so I wouldn't kick myself out.
* **What happened:** After enabling UFW, my second Nmap scan (`nmap-after.txt`) still showed `22` and `80` open, while the other ports shifted from **closed** to **filtered**—meaning the firewall quietly dropped probes instead of replying "nothing here," and the scan took noticeably longer.

## 3. Switching SSH to Keys & Turning Off Passwords
* **What I did:** Created an `ed25519` key pair, put the public key in `~/.ssh/authorized_keys` with `700`/`600` permissions, tested key login in a new window, and added `/etc/ssh/sshd_config.d/00-netguard.conf` to disable password and root logins (`MaxAuthTries 3`).
* **Why:** Password logins are an easy target for automated guesses, and direct root login adds unnecessary risk.
* **What happened:** Logging in with my key worked without a password, while forcing password-only auth (`ssh -o PubkeyAuthentication=no`) and trying `root` got rejected with `Permission denied (publickey)`.

## 4. Setting Up Fail2ban (and Getting Myself Banned)
* **What I did:** Installed Fail2ban, set up `/etc/fail2ban/jail.local` (`bantime = 10m`, `findtime = 10m`, `maxretry = 3`, `sshd` enabled), and deliberately failed SSH logins a few times to test it.
* **Why:** Automatically block IPs that keep failing login attempts.
* **What happened:** It worked—my Windows Default Switch IP got banned and my SSH session timed out. I hopped into the Hyper-V console, checked `fail2ban-client status sshd`, and unbanned my IP from there.

## 5. Looking at Traffic in Wireshark
* **What I did:** Captured packets on `vEthernet (Default Switch)` while hitting the Nginx page over HTTP (`curl.exe http://172.21.197.238`) and while starting an SSH session, and checked TCP handshakes (`SYN`, `SYN-ACK`, `ACK`).
* **Why:** Seeing plain text vs. encrypted traffic makes the security difference obvious.
* **What happened:** Following the TCP stream on HTTP showed the request and page in plain text, while SSH traffic stayed unreadable/encrypted.

## 6. After Hardening: Lynis Score
* **What I did:** Ran Lynis again (`lynis-after.txt`) and compared it side by side with `lynis-before.txt`.
* **Why:** See if my changes moved the score.
* **What happened:** My score went from **63** to **68**. The bump wasn't huge because Lynis checks hundreds of system, kernel, and logging details beyond firewall and SSH basics—which is good context to keep in mind.This lab covers the basics (updates, firewall, SSH, Fail2ban).Lynis also gives points for many things I did not change, such as kernel settings, file permissions, logging and auditing.

## References
* Ubuntu Server & UFW documentation
* Nmap documentation
* OpenSSH & Fail2ban documentation
* Lynis & Wireshark documentation
