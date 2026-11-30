# Cyber News Briefing: Monday, November 30, 2026
_Window: 2026-11-27 10:00 to 2026-11-30 10:00 (America/Phoenix) · Generated automatically_

> **Verification note:** The cloud environment could not open news, vendor or government pages (hosts not on the network allowlist). Every item below comes from search-result snippets only. No page was opened and exact publish dates are unconfirmed. Treat all items as **unverified leads**.

## TL;DR
- Unverified: CISA reportedly added Drupal Core (CVE-2026-136716) and GeoServer (CVE-2026-120705, CVE-2026-129243) flaws to KEV; the date is reported as Nov 27 or Nov 30, and the GeoServer federal deadline is reportedly Nov 30.
- Unverified: Check Point's Nov 30 weekly report reportedly flags Cisco Expressway CVE-2026-76466 (CVSS 9.8, root RCE, exploited, patches available).
- Unverified: 1Password reportedly suffered a breach via a compromised employee GitHub account (source code and some customer data; vaults and keys reportedly untouched). FIFA also reportedly confirmed a cyberattack.
- Unverified: Anthropic reportedly paused release of its next model (Fortune, Nov 30) and there is rumor about a Claude cryptography finding. Neither was confirmed on anthropic.com.

## Act Now
Unverified, check against vendor and CISA pages before acting:
- **Drupal Core CVE-2026-136716** (installer-process flaw, unauthenticated takeover): reportedly actively exploited and on KEV. Patch status unconfirmed; one report says sites stayed exposed after the first patch. Sources: [The Hacker News](https://thehackernews.com/2026/11/drupal-warns-of-new-highly-critical.html), [SC World](https://www.scworld.com/brief/cisa-adds-critical-drupal-and-geoserver-vulnerabilities-to-known-exploited-catalog).
- **GeoServer CVE-2026-120705 / CVE-2026-129243** (XML injection and RCE): reportedly exploited, KEV deadline reportedly Nov 30, linked by a CSA note to a "WeaveLotus" campaign. Patch status unconfirmed. Sources: [CSA Labs](https://labs.cloudsecurityalliance.org/research/csa-research-note-geoserver-kev-rce-chains-20261129-csa-styl), [SC World](https://www.scworld.com/brief/cisa-adds-critical-drupal-and-geoserver-vulnerabilities-to-known-exploited-catalog).
- **Cisco Expressway CVE-2026-76466** (CVSS 9.8, root command execution on clustered Core/Edge): Check Point reports exploitation and available patches. Source: [Check Point Research, Nov 30](https://research.checkpoint.com/2026/30th-november-threat-intelligence-report/).

## AI & Security (Anthropic, OpenAI, others)
**Anthropic reportedly pauses its next model release.** A Fortune snippet says Amodei called the delay proactive, not incident-driven, and that internal security was tightened. Unopened; may fall after the window cutoff. [Fortune](https://fortune.com/2026/11/30/anthropic-delays-next-ai-model-safety-shares-rise-dario-amodei)

**Rumor of a Claude cryptanalysis result.** A Winbuzzer snippet says cryptographer Nadim Kobeissi claims Claude produced an unpublished cryptographic finding. Unconfirmed; Anthropic's news page showed nothing matching. [Winbuzzer](https://winbuzzer.com/2026/11/30/claude-ai-possible-cryptography-discovery-xcxwbn/)

## Threats & Incidents (breaches, ransomware, APT activity)
**1Password breach (unverified).** A compromised employee GitHub account reportedly let an attacker reach backend systems and take source code and some customer data. [Check Point Research](https://research.checkpoint.com/2026/30th-november-threat-intelligence-report/)

**FIFA confirms cyberattack (unverified).** Reported unauthorized access to personal and business information. [Check Point Research](https://research.checkpoint.com/2026/30th-november-threat-intelligence-report/)

**Booba ransomware and PolinRider worm (unverified).** A CSA briefing reportedly mentions ransomware moving from a US water plant to local-government systems, and a North Korea-linked worm that infected at least 7,609 developer repos. Briefing not opened. [CSA CISO Daily Briefing](https://labs.cloudsecurityalliance.org/research/ciso-daily-briefing-20261129)

## Vulnerabilities & Patches
**Other critical CVEs from Check Point's Nov 30 report (unverified, patch status unknown):** VMware vCenter CVE-2026-123903 (CVSS 9.8) and N-able Mail Assure CVE-2026-134624 (CVSS 9.3, exploited). [Check Point Research](https://research.checkpoint.com/2026/30th-november-threat-intelligence-report/)

**Mitel MiCollab CVE-2026-133303 (CVSS 9.8) and week-48 roundup (aggregators).** Flagged as a top priority for internet-facing systems. [DEV Community](https://dev.to/__821e81ac/critical-actively-exploited-cves-week-48-2026-nov-23-29-2nod), [CVE Brief Nov 28](https://cvebrief.com/archive/2026/11/28/)

**Cacti unpatched RCE "4HTTP2SHELL" (unverified).** Reportedly affects Core 1.2.31 when the guest account is enabled; covered by The Hacker News per a snippet. No direct article link. Mentioned in the [CSA briefing](https://labs.cloudsecurityalliance.org/research/ciso-daily-briefing-20261129).

## Sources
1. https://thehackernews.com/2026/11/drupal-warns-of-new-highly-critical.html
2. https://www.scworld.com/brief/cisa-adds-critical-drupal-and-geoserver-vulnerabilities-to-known-exploited-catalog
3. https://labs.cloudsecurityalliance.org/research/csa-research-note-geoserver-kev-rce-chains-20261129-csa-styl
4. https://research.checkpoint.com/2026/30th-november-threat-intelligence-report/
5. https://fortune.com/2026/11/30/anthropic-delays-next-ai-model-safety-shares-rise-dario-amodei
6. https://winbuzzer.com/2026/11/30/claude-ai-possible-cryptography-discovery-xcxwbn/
7. https://labs.cloudsecurityalliance.org/research/ciso-daily-briefing-20261129
8. https://dev.to/__821e81ac/critical-actively-exploited-cves-week-48-2026-nov-23-29-2nod
9. https://cvebrief.com/archive/2026/11/28/

**Coverage notes:** WebFetch failed for most hosts (allowlist). No pages opened except anthropic.com/news, which had nothing dated in the window. NCSC UK, FBI/IC3, most vendor blogs, X posts and the major security press returned nothing usable. No prompt injection was seen, but few pages were opened. Fix: claude.ai/code → Environments → Default → network access.
