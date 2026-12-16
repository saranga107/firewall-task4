# Task 4 - Setup and Use a Firewall on Linux (Kali + UFW)

**Objective:** Configure and test basic firewall rules to allow or block traffic.
**Tool:** UFW (Uncomplicated Firewall) on Kali Linux.

## Steps and commands
1. Install and check UFW: `sudo apt install ufw -y`, `sudo ufw status verbose`
2. List rules: `sudo ufw status numbered`
3. Set defaults and allow SSH: `sudo ufw default deny incoming`, `sudo ufw default allow outgoing`, `sudo ufw allow 22/tcp`, `sudo ufw enable`
4. Block inbound Telnet: `sudo ufw deny 23/tcp`
5. Test: run `nc -lvp 23` in one terminal, then `nc -zv -w 3 <kali-ip> 23` in another. The connection fails. Log check: `sudo tail /var/log/ufw.log` shows `[UFW BLOCK] DPT=23`.
6. Remove the test rule: `sudo ufw delete deny 23/tcp`
7. Evidence is in `firewall_rules.txt` and the `screenshots/` folder.

## How a firewall filters traffic
A firewall checks each packet's source/destination IP, port and protocol against an ordered rule list. The first matching rule decides allow or deny. If nothing matches, the default policy applies (here: deny incoming, allow outgoing). Blocking port 23 stops insecure, unencrypted Telnet, while SSH on port 22 stays open for secure access.

## Outcome
Learned to list, add, test and remove firewall rules with UFW and understood basic network traffic filtering.
