# Cyber News Briefing: Tuesday, December 1, 2026
_Window: 2026-11-30 10:00 to 2026-12-01 10:00 (America/Phoenix) · Generated automatically_

## TL;DR
- CISA added an actively exploited Rejetto HFS flaw (CVE-2026-61500) to KEV; federal deadline Dec 3.
- Movable Type has a CVSS 9.8 command-injection RCE under active exploitation; fixed versions are available.
- A critical WP Rocket unauthenticated RCE (CVSS 9.8) is reportedly being targeted.
- Check Point's Nov 30 weekly report covers new espionage groups, AI-assisted attacks on Swiss organizations and exploited GeoServer flaws.
- Coverage is thin: most sources were unreachable and all items below come from search snippets, not opened pages.

## Act Now
- **Rejetto HTTP File Server (HFS) 3.0.0–3.2.0, CVE-2026-61500:** actively exploited, in CISA KEV, federal due date Dec 3. Vendor patch status not confirmed; upgrade or remove internet-facing HFS. ([Security Affairs][1])
- **Movable Type, CVE-2026-125615 (CVSS 9.8):** command injection in `mt-wizard.cgi`, reported as actively exploited. Six Apart fixed it in 9.3.2, 9.0.12 and 8.8.8; deleting `mt-wizard.cgi` is a workaround. ([SecurityOnline][2])
- **WP Rocket (WordPress), CVE-2026-125812 (CVSS 9.8):** unauthenticated RCE (writes and executes PHP), reportedly targeted by attackers. Patch status not seen; check for a plugin update. ([The Hacker News][3])

## Threats & Incidents
- **Check Point Research weekly report (Nov 30):** covers WeaveLotus (suspected Vietnam-linked espionage against Southeast Asian military and government targets), Volant Manticore (a new Iranian MOIS-linked group) and five AI-assisted attacks on Swiss organizations, four of them successful. ([Check Point Research][4])
- **Dark web sales of claimed Google account hijack and Windows zero-days:** sellers advertise a purported one-click Google account hijack and Windows zero-days, including a tool that allegedly blocks Defender updates. These are seller claims, not confirmed in use. ([Cybersecurity News][5])

## Vulnerabilities & Patches
- **GeoServer CVE-2026-120705 (CVSS 8.6) and CVE-2026-129243 (CVSS 8.8):** reported as actively exploited per Check Point's weekly report. ([Check Point Research][4])
- **TYPO3 CMS, CVE-2026-125160:** medium-severity information disclosure added to KEV (due Dec 14); TYPO3 has released patched versions. ([Security Affairs][1])

## Government & Policy
- **CISA KEV additions (Nov 30):** Rejetto HFS and TYPO3 CMS flaws added to the catalog. ([Security Affairs][1])

## Worth Watching on X (unverified)
No X posts could be retrieved; search returned none.

## Sources
1. https://securityaffairs.com/204439/security/u-s-cisa-adds-rejetto-http-file-server-and-typo3-cms-flaws-to-its-known-exploited-vulnerabilities-catalog.html
2. https://securityonline.info/cve-2026-125615-movable-type-rce-vulnerability/
3. https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html
4. https://research.checkpoint.com/2026/30th-november-threat-intelligence-report/
5. https://cybersecuritynews.com/one-click-google-account

[1]: https://securityaffairs.com/204439/security/u-s-cisa-adds-rejetto-http-file-server-and-typo3-cms-flaws-to-its-known-exploited-vulnerabilities-catalog.html
[2]: https://securityonline.info/cve-2026-125615-movable-type-rce-vulnerability/
[3]: https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html
[4]: https://research.checkpoint.com/2026/30th-november-threat-intelligence-report/
[5]: https://cybersecuritynews.com/one-click-google-account

**Coverage notes:** Most sources (openai.com, cisa.gov, BleepingComputer, The Record, SecurityWeek, The Hacker News, Check Point, etc.) were unreachable from the cloud environment (DNS failures), so every item comes from search snippets and was not opened; exact publish times and CVE numbers are unverified and should be checked against CISA KEV/NVD. Anthropic's news page showed no post in the window. Nothing found in-window for OpenAI, Google, Microsoft, NCSC UK, FBI/IC3 or other vendor blogs. No prompt injection observed.
