# Cyber News Briefing: Monday, December 7, 2026
_Window: 2026-12-04 10:00 to 2026-12-07 10:00 (America/Phoenix) · Generated automatically_

## TL;DR
- **Unverified (snippet only):** Microsoft reportedly disclosed an actively exploited, unpatched Exchange Server zero-day (CVE-2026-145693, CVSS 9.3) on Dec 6.
- Anthropic and OpenAI jointly disclosed long-standing mathematical weaknesses in some internet encryption found while testing pre-release models; they say NIST post-quantum standards are unaffected.
- **Unverified:** South Korea's NHN Cloud reportedly confirmed a breach of an AI data center via an Nvidia GPU driver flaw.
- Coverage is very thin this run: most news, government and vendor sites were blocked by the network allowlist.

## Act Now
**Exchange Server zero-day CVE-2026-145693 (unverified, from search snippets only).** Search results state Microsoft disclosed on Dec 6, 2026 an unauthenticated, actively exploited Exchange Server flaw (CVSS 9.3) with no patch yet; the interim fix is reportedly the same mitigation used for CVE-2026-42897. Exchange admins should check the Microsoft advisory directly and apply the mitigation. Sources: [Microsoft Tech Community](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588), [BleepingComputer](https://www.bleepingcomputer.com/news/security/microsoft-warns-of-exchange-server-zero-day-exploited-in-attacks/), [Security Affairs](https://securityaffairs.com/204856/security/microsoft-warns-of-actively-exploited-exchange-server-zero-day-vulnerability.html).

## AI & Security (Anthropic, OpenAI, others)
**Anthropic and OpenAI issue joint statement on cryptography weaknesses (Dec 5).** Researchers at both labs separately found long-standing mathematical weaknesses in some internet encryption while evaluating pre-release models. They say the flaws do not affect NIST post-quantum standards or pose an immediate public threat, are coordinating disclosure with the US government, and support a faster move to post-quantum cryptography. Sources: [Anthropic](https://www.anthropic.com/news/joint-statement-cryptography); unverified secondary coverage: [The Hacker News](https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html) (reports the attack needs far more compute than known methods).

## Threats & Incidents (breaches, ransomware, APT activity)
**NHN Cloud confirms GPU-driver breach at AI data center (Dec 7, unverified).** The South Korean provider reportedly said attackers breached its Gwangju National AI data center through an Nvidia GPU driver flaw, compromising the hypervisor that separates customer VMs. No personal data leak was confirmed. Source (snippet only): [Dataconomy](https://dataconomy.com/2026/12/07/nhn-cloud-confirms-nvidia-gpu-driver-breach-at-ai-data/).

## Sources
1. https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588
2. https://www.bleepingcomputer.com/news/security/microsoft-warns-of-exchange-server-zero-day-exploited-in-attacks/
3. https://securityaffairs.com/204856/security/microsoft-warns-of-actively-exploited-exchange-server-zero-day-vulnerability.html
4. https://www.anthropic.com/news/joint-statement-cryptography
5. https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html
6. https://dataconomy.com/2026/12/07/nhn-cloud-confirms-nvidia-gpu-driver-breach-at-ai-data/

**Coverage notes:** CISA, NCSC UK, FBI/IC3, vendor threat-intel blogs, OpenAI, and nearly all security press sites were unreachable (blocked by the network allowlist), so government advisories and KEV additions in the window are not covered. Only the Anthropic item was opened; the others rest on search snippets. No X posts were found. No prompt injection seen.
