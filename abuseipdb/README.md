# AbuseIPDB: IP Reputation Checks for SOC L1

**What this is:** AbuseIPDB is a community database of reports against IP addresses. When an alert names an outside IP, an L1 analyst checks its history here before deciding to ignore, monitor or escalate.

**What I did:** On 14 December 2026 I checked four public IPs, chosen to show four different situations. These are practice lookups, not a real incident. Scores and report counts change over time, so the numbers are as of that day.

**How I read a result:**
1. History: abuse confidence score, total reports, distinct reporters, time of the latest report, report categories.
2. Context: usage type and the report comments, to judge whether the history can be trusted.
3. Verdict: ignore, monitor or escalate, with a reason.

## Summary

| Case | IP type | Score | Reports (reporters) | Latest report | Verdict |
|---|---|---|---|---|---|
| 1 | Google Public DNS | 0% | 586 (181) | 25 min ago | Ignore |
| 2 | Tor exit node | 100% | 17,402 (1,791) | 3 hours ago | Escalate if in an alert |
| 3 | Hosting provider IP | 100% | 11,886 (516) | 7 min ago | Escalate if in an alert |
| 4 | My own mobile IP | 0% | None on file | None | No evidence here; decide from the alert |

## Case 1: A known public service with many reports (8.8.8.8)

**AbuseIPDB showed:**
- Score 0% (low risk). 586 total reports from 181 reporters. The latest report was 25 minutes before I checked. In the last 60 days: 189 reports from 39 reporters.
- ISP Google LLC, usage type Content Delivery Network, hostname dns.google.
- The page labelled it neutral activity and said it is on the whitelist as Google Public DNS.

**My reading:** Many reports, but this is Google's public DNS service, which AbuseIPDB whitelists. A high report count is not the same as risk.

**Verdict: Ignore**, as long as the traffic matches normal DNS behaviour.

![Case 1](abuseipdb-google-dns.png)

## Case 2: A Tor exit node with a very high score (80.67.167.81)

**AbuseIPDB showed:**
- Score 100%. 17,402 reports from 1,791 reporters. Latest report 3 hours before I checked (2026-12-14 00:23 UTC).
- ISP Association MilkyWan, usage type Fixed Line ISP, hostname 80-67-167-81.cust.milkywan.net, France (Paris). Tor status: Tor exit node.
- Report categories: Web App Attacks, Brute Force, Hacking, Port Scan, Bad WebBot.
- Latest report: a honeypot logged an HTTP GET request that tried to run commands on the server and download a script.

**My reading:** Strong history, many reporters, and a recent report describing remote command execution. A Tor exit node carries traffic from many different people, so the IP shows where the traffic left Tor, not who sent it. The score and Tor status alone do not prove an attack on my organisation. The usage type says Fixed Line ISP even though this is a Tor exit, so usage type alone does not tell the whole story.

**Verdict: Escalate** (request a block) if this IP appears in an alert on my organisation's systems.

![Case 2](abuseipdb-tor-exit.png)

## Case 3: A hosting IP with recent reports (204.76.203.38)

**AbuseIPDB showed:**
- Score 100%. 11,886 reports from 516 reporters. Latest report 7 minutes before I checked (2026-12-14 04:11 UTC).
- ISP Intelligence Hosting LLC, usage type Data Center / Web Hosting / Transit, hostname 204.76.203.38.ptr.pfcloud.network.
- Report categories: Port Scan, Hacking, Brute Force, Web App Attack, Bad WebBot.
- Latest report: a connection to TCP port 31322 was blocked by a honeypot.

**My reading:** A rented-server IP with a high score, a large volume from many reporters, a very recent report and categories that fit attacker behaviour. Hosting alone does not prove malicious use, but here the history supports it.

**Verdict: Escalate** (request a block) if it appears in an alert. Example practice alert: repeated failed logins from this IP. Next step: block it at the firewall and check whether any login from it succeeded.

![Case 3](abuseipdb-hosting.png)

## Case 4: My own mobile IP, with no reports (address not shown)

**AbuseIPDB showed:**
- Score 0%, labelled neutral activity. The page said the IP was not found in the database and that no one had reported it.
- ISP Reliance Jio Infocomm, usage type Mobile ISP, country India.
- The page itself warned that a 0% score does not mean the address is guaranteed safe, because IPs are frequently reassigned.

**A second source:** IPinfo showed the same IP as a mobile connection shared by roughly 100 devices, and labelled it a residential proxy exit. I cannot tell which device behind the shared address caused that label.

**My reading:** AbuseIPDB gives no evidence either way for this IP. A mobile carrier IP is shared and reassigned, so even a bad report would not prove anything about one user. The decision would have to come from the alert itself.

**Verdict: No decision from reputation alone.** I would judge the alert on its own evidence.

## Limits I noticed
- A high report count is not the same as risk (Case 1).
- A 0% score does not prove an IP is safe. A new attacker may have no reports yet (Case 4).
- Mobile and home IPs are shared and reassigned, so reports and labels may belong to someone else.
- A Tor exit shows where traffic left Tor, not who sent it (Case 2).
- Reports are community submissions and can be wrong.
- A search engine's AI answer once gave me the wrong IP for myself, so I now verify with a direct lookup.
- AbuseIPDB is one source. The decision also needs the alert, internal logs and the company procedure.
