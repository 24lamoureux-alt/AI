# Cyber News Briefing: Wednesday, December 9, 2026
_Window: 2026-12-08 10:00 to 2026-12-09 10:00 (America/Phoenix) · Generated automatically_

> **Reliability warning:** The cloud environment blocks most news and government sites, so no page could be opened. Every item below comes from search-result snippets only. Dates, CVE IDs and counts are unconfirmed unless stated. Verify against primary sources before acting.

## TL;DR
- Reported: Microsoft Exchange Server OWA zero-day exploited in the wild, with no permanent patch; CISA reportedly set a Dec 10 federal mitigation deadline (unverified).
- Microsoft's December Patch Tuesday (Dec 8) reportedly fixed 1,541 flaws; sources disagree on whether it had two or four zero-days.
- Fortra reportedly revoked all Cobalt Strike license keys after an "AI-driven" security incident.
- SAP's December update reportedly includes two max-severity flaws (Commerce Cloud, API Gateway).
- Reported F5 BIG-IP APM actively exploited RCE fix (NCSC-NL relay, unverified).

## Act Now
- **Exchange Server OWA zero-day (reported CVE-2026-145693, unverified ID).** Reportedly an XSS flaw exploited when a user opens a crafted email in Outlook Web Access. No permanent fix; Microsoft reportedly says the Exchange Emergency Mitigation Service auto-mitigates on Exchange SE. CISA reportedly added it to KEV with a Dec 10 deadline. Apply Microsoft's mitigation and check the official advisory. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/microsoft-warns-of-exchange-server-zero-day-exploited-in-attacks/), [CISA deadline story](https://bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday), [Cybersecuritynews](https://cybersecuritynews.com/exchange-server-0-day-exploited/)). Note: the CVE ID format looks irregular, so confirm it.
- **F5 BIG-IP Access Policy Manager (unverified).** NCSC-NL reportedly advises that F5 fixed an actively exploited unauthenticated code-execution flaw when VDI is configured. CVE and versions unconfirmed. ([NCSC-NL relay](https://defconlevel.com/alert/2026-12-09-ncsc-nl-advisories-f5-networks-remedies-actively-exploited-vulnerability-in-big-ip-access-policy-manager))

## AI & Security (Anthropic, OpenAI, others)
- **No confirmed in-window items from Anthropic, OpenAI, Google or Microsoft.** Latest Anthropic threat report found was Sept 2026 ([link](https://www.anthropic.com/threat-intelligence-report-september-2026)).
- **Fortra revokes Cobalt Strike licenses after "AI-driven" incident.** Fortra reportedly took its download server offline and has not said how attackers got in. ([BleepingComputer](https://bleepingcomputer.com/news/security/fortra-revokes-all-cobalt-strike-license-keys-after-cyberattack), [The Record](https://therecord.media/fortra-revokes-cobalt-strike-licenses-ai-driven-incident))
- **AI coding agents targeted by prompt injection (date unconfirmed, December).** The Hacker News reportedly covers 531 websites trying to trick coding agents into leaking git repos. ([The Hacker News](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html))

## Threats & Incidents (breaches, ransomware, APT activity)
Dates for these are unconfirmed and may precede the window:
- **HashiCorp GitHub breach (reported Dec 7).** Bot accounts reportedly pushed credential-stealing workflows to 12 repos, exposing release-signing keys and tokens. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/))
- **Munich Re offline worldwide after cyberattacks** (approx. Dec 3-8). ([The Record](https://therecord.media/munich-re-cyber-insurance-offline))
- **AGCO manufacturing disruption after PTx attack** (approx. Dec 3-8). ([The Record](https://therecord.media/agco-agriculture-company-ptx-hacked))
- **State Department confirms attack on SHIFTS diplomat payment system** (approx. Dec 3-8). ([The Record](https://therecord.media/state-department-confirms-cyberattack-on-diplomat-payment-system))
- **BRED (France) customer data breach** (approx. Dec 3-8). ([The Record](https://therecord.media/france-cyberattack-bred-breach))

## Vulnerabilities & Patches
- **Microsoft December 2026 Patch Tuesday.** Headline says 1,541 flaws and four zero-days; another source says two exploited zero-days and a wormable Windows OLE bug. Counts conflict. ([BleepingComputer](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/), [HelpWizards](https://helpwizards.com/tech-news/december-patch-tuesday-zero-days-december-2026.html))
- **SAP December update (Dec 9).** 24 fixes, two max severity in Commerce Cloud and API Gateway. ([BleepingComputer](https://bleepingcomputer.com/news/security/sap-patches-max-severity-flaws-in-commerce-cloud-api-gateway))
- **.NET 'NemesIIS' flaw (reported CVE-2026-142748, CVSS 9.8).** SecurityWeek headline says exploited within hours of disclosure; date and patch status unknown. ([SecurityWeek](https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/))
- **TeamViewer max-severity RCE chain (reported Dec 7).** No sign of exploitation. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/teamviewer-urges-customers-to-patch-max-severity-rce-chain/))
- **Azure API Management zero-day (reported Dec 7, likely pre-window).** ([BleepingComputer](https://bleepingcomputer.com/news/security/cisa-warns-of-microsoft-azure-vulnerability-exploited-in-attacks))

## Government & Policy
- **US agencies' cryptography warnings (approx. Dec 3-8).** CISA, ONCD and NSA reportedly cited AI-firm discoveries affecting cryptography and urged faster quantum-resistance migration; UK NCSC said its own encryption threat is separate. ([The Record](https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance), [The Record](https://therecord.media/uk-cryptography-cyber-encryption))

## Worth Watching on X (unverified)
No X posts could be retrieved; search returned no x.com results.

## Sources
1. https://www.bleepingcomputer.com/news/security/microsoft-warns-of-exchange-server-zero-day-exploited-in-attacks/
2. https://bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday
3. https://cybersecuritynews.com/exchange-server-0-day-exploited/
4. https://defconlevel.com/alert/2026-12-09-ncsc-nl-advisories-f5-networks-remedies-actively-exploited-vulnerability-in-big-ip-access-policy-manager
5. https://www.anthropic.com/threat-intelligence-report-september-2026
6. https://bleepingcomputer.com/news/security/fortra-revokes-all-cobalt-strike-license-keys-after-cyberattack
7. https://therecord.media/fortra-revokes-cobalt-strike-licenses-ai-driven-incident
8. https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html
9. https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/
10. https://therecord.media/munich-re-cyber-insurance-offline
11. https://therecord.media/agco-agriculture-company-ptx-hacked
12. https://therecord.media/state-department-confirms-cyberattack-on-diplomat-payment-system
13. https://therecord.media/france-cyberattack-bred-breach
14. https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/
15. https://helpwizards.com/tech-news/december-patch-tuesday-zero-days-december-2026.html
16. https://bleepingcomputer.com/news/security/sap-patches-max-severity-flaws-in-commerce-cloud-api-gateway
17. https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/
18. https://www.bleepingcomputer.com/news/security/teamviewer-urges-customers-to-patch-max-severity-rce-chain/
19. https://bleepingcomputer.com/news/security/cisa-warns-of-microsoft-azure-vulnerability-exploited-in-attacks
20. https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance
21. https://therecord.media/uk-cryptography-cyber-encryption

**Coverage notes:** WebFetch was blocked (DNS failures) for bleepingcomputer.com, therecord.media and others; all items are search-snippet-only. NCSC UK, FBI/IC3, most vendor threat-intel blogs, Krebs, Dark Reading, Ars, Wired, 404 Media and X were not covered. No prompt injection observed. Fix: allow these hosts in claude.ai/code → Environments → Default → network access.
