# Cyber News Briefing: Monday, December 21, 2026
_Window: 2026-12-18 10:00 to 2026-12-21 10:00 (America/Phoenix) · Generated automatically_

## TL;DR
- Anthropic says it will block Claude from LLM pretraining research starting with its next Opus model, as a safeguard against faster AI progress outrunning oversight.
- Microsoft published an analysis of CyberStrikeAI, an AI-powered open-source pen-testing platform that threat actors have misused.
- Unverified lead: search results point to heavy exploitation of a critical IIS/ASP.NET flaw ("NemesIIS") by ransomware groups. Dates and CVE ID could not be confirmed. See Threats.
- Coverage was very thin: most news, government and vendor sites were unreachable from this environment.

## Act Now
Nothing confirmed urgent today. Unverified lead: a critical IIS/ASP.NET flaw reportedly patched by Microsoft on Dec 8 and added to CISA's KEV catalog on Dec 9. If you run IIS with ASP.NET, check that the December Microsoft patches are installed. Details unconfirmed; see below.

## AI & Security (Anthropic, OpenAI, others)
**Anthropic to block Claude from LLM pretraining research.** Starting with its next Opus model, Anthropic will block Claude from helping with LLM pretraining research, and it has changed how it trains public models so they improve more slowly at LLM R&D. It says this reduces risks from dangerous models spreading and from AI progress outpacing oversight, and admits the blocks will sometimes catch legitimate work. Dated Dec 18 (time of day not shown, so it may predate the window). [Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research)

**Microsoft analyzes CyberStrikeAI, an agentic offensive framework.** Microsoft Security Research describes an open-source AI-powered pen-testing platform that threat actors have misused since early 2026, and links its infrastructure to an intrusion at an ISP. Advice for defenders: shrink the external attack surface, protect credentials, limit lateral movement and outbound traffic, and detect intrusions early. Dated Dec 21. [Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/21/beyond-artex-what-cyberstrikeai-teaches-defenders-about-agentic-offensive-frameworks/)

## Threats & Incidents (breaches, ransomware, APT activity)
**Unverified lead: ransomware groups exploiting "NemesIIS" IIS/ASP.NET flaw.** Search-result snippets (pages not opened, publish dates not confirmed) describe a critical, unauthenticated remote-code-execution flaw in IIS with ASP.NET, patched by Microsoft Dec 8, added to CISA KEV Dec 9, and used by ransomware gangs (Weaxor and others per Sophos). The CVE ID in the snippets could not be verified, so it is omitted here. Treat as a lead to confirm, not as established fact. Related coverage seen in search: [The Record](https://therecord.media/cisa-researchers-warn-of-ransomware-gangs-exploiting-nemesIIS), [BleepingComputer](https://bleepingcomputer.com/news/security/nemesiis-exploitation-from-reconnaissance-to-ransomware), [Dark Reading](https://darkreading.com/vulnerabilities-threats/nemesiis-exploitation-surges-attackers-asp-net-keys), [Sophos](https://www.sophos.com/es-es/blog/nemesiis-leads-to-multiple-strains-of-ransomware).

## Sources
1. https://www.anthropic.com/news/expanding-safeguards-ai-research
2. https://www.microsoft.com/en-us/security/blog/2026/12/21/beyond-artex-what-cyberstrikeai-teaches-defenders-about-agentic-offensive-frameworks/
3. https://therecord.media/cisa-researchers-warn-of-ransomware-gangs-exploiting-nemesIIS
4. https://bleepingcomputer.com/news/security/nemesiis-exploitation-from-reconnaissance-to-ransomware
5. https://darkreading.com/vulnerabilities-threats/nemesiis-exploitation-surges-attackers-asp-net-keys
6. https://www.sophos.com/es-es/blog/nemesiis-leads-to-multiple-strains-of-ransomware

**Coverage notes:** The environment's network allowlist blocked cisa.gov, openai.com, bleepingcomputer.com, therecord.media, thehackernews.com, securityweek.com and others, so government advisories, OpenAI, vendor threat intel and most press could not be read. No X posts were found. Items 1 and 2 were opened directly; the NemesIIS lead rests on search snippets only. CISA's Dec 16 KEV batch (22 entries) predates the window and is not detailed. No prompt injection was seen.
