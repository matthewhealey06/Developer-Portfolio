---
title: "My First Machine - Meow"
date: 2026-12-26
description: "My first machine after months of learning."
tags: ["Machine", "fundamentals", "nmap"]
draft: false
---

Theres many write-ups on the machine 'Meow', so this will be a little bit different from others.

So... This is the first machine I've solved after ~3 months of studying, so I didn't know what to expect, previously I had been learning 'Password Attacks' and 'Attacking Common Services', so it had been a while since using nmap.

I didn't forget anything so the Machine was easy enough although I faced 1 small problem.

1. Attempt #1 - I had loaded up the machine, turned on openvpn to coonect to my VM however I noticed after using `ping -c3 10.129.x.x` I had 100% packet loss. Therefore any result on `nmap` wouldn't work. Confused I restarted the machine; same result. So I stopped, I thought what it could be which was going wrong. I was using Mobile Data, could it be that? How about the openvpn? Do machines require a different vpn? The answer **yes**.

2. Attempt #2 - Now I had downloaded the new machine VPN, I tried again `ping 10.129.x.x`, it worked, I had a connection to the RHOST. Ran `nmap` scan and found an open port on p23 (telnet) so I thought I'd try to connect with username root using `telnet -l root 10.129.x.x` - it worked! From there I followed the questions steps, it asked for 'flag.txt' so i used `ls`, saw it was in the directory I was in and simply used `cat flag.txt` to capture the flag and submit the answer.

Yet, after this. I thought - "what if root didn't work?". Is there a better way to find what usernames might be avaliable rather than just guessing root. So I searched it; the answer confirmed what I thought.

Normally you would simply type `telnet RHOST` to see; does it name the host? the OS? a product? This then shapes everything   
You search online for what you find, then try credentials in order of likeliness. Trying blanks first e.g. `root` or `admin`, and if nothing works usong Hydra against a wordlist.

Further, if you get no where, thats where you would pivot, search other places to see if you can gain a foothold elsewhere.

---

How to fix it (depending on your situation):

1. First, make the decision if you need telnet, if not... Kill it. If you use Linux `sudo systemctl stop telnet.socket inetd xinetd` to disable it, followed by `sudo apt remove telnetd`
2. Replace it with SSH - SSH does the same job but it is encrypted, so if you find you need remote access, this is the solution, although it's a similar fix. First `openssh-server`, confirm you can log in; then remove telnet (follow point 1). Then in /etc/ssh/sshd_config disable root log in - `PermitRootLogin no`.

If telnet is unavoidable, restrict it by firewall to a trusted managment network, and enforce strong credentials.