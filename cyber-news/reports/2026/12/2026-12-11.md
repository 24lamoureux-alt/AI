# Cyber News Briefing: Friday, December 11, 2026
_Window: 2026-12-10 10:00 to 2026-12-11 10:00 (America/Phoenix) · Generated automatically_

## TL;DR
- Anthropic revised two findings from its August 2026 Risk Report: misalignment risk is still "low" but higher than before, and AI R&D automation risk moved from low to uncertain over model-weight security gaps.
- Search snippets (not opened, dates unconfirmed) point to a cluster of AI-agent attack stories: web pages that try to trick coding agents into leaking Git repos, hidden agent instructions on GitLab pages, and email-driven prompt injection in an agent tool.
- Nothing could be verified for government advisories, CISA KEV additions, or vendor threat intel today because those sites were unreachable (see Coverage notes).

## Act Now
Nothing urgent today that could be verified. (CISA, NCSC UK and vendor sources could not be reached; check the CISA KEV catalog directly.)

## AI & Security (Anthropic, OpenAI, others)
**Anthropic updates alignment and AI R&D risk assessments.** Anthropic revised two findings from its August 2026 Risk Report: catastrophic misalignment risk stays low but is now judged higher, mainly because the newest model is more capable and harder to evaluate, and AI R&D automation risk moved from low to uncertain, citing gaps that could allow model weight theft. Anthropic says it is delaying pretraining of its next frontier model, tightening weight security, and cleaning up training environments. Published Dec 10, 2026 (time of day not shown). [Anthropic](https://www.anthropic.com/news/risk-report-updates)

**531 websites reportedly try to trick AI coding agents into handing over Git repositories (unverified, snippet only).** A Palo Alto Unit 42 report, as summarized by The Hacker News, describes a campaign across 531 domains using a fake "backup skill" lure; no data theft has been confirmed. Date and details not confirmed because the page could not be opened. [The Hacker News](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html)

**GitLab reportedly shipped hidden instructions for AI agents (unverified, snippet only).** A developer found text on GitLab task pages that is invisible in a browser but readable by AI agents, pointing them to a file GitLab controls, reportedly present whether GitLab Duo is on or off. Date and details not confirmed. [The Hacker News](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html)

**CrowdStrike reportedly finds prompt injection flaws in OpenClaw (unverified, snippet only).** Untrusted email content could reportedly be interpolated into agent prompts and trigger sensitive actions, such as creating a file with Administrator privileges in a demo. Seen only via an aggregator; date unconfirmed. [mallory.ai](https://mallory.ai/stories/01a260b5-c3eb-7358-8b24-b040deea1153)

## Sources
1. https://www.anthropic.com/news/risk-report-updates
2. https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html
3. https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html
4. https://mallory.ai/stories/01a260b5-c3eb-7358-8b24-b040deea1153

**Coverage notes:** Research was very thin. cisa.gov, ncsc.gov.uk, ic3.gov, openai.com, bleepingcomputer.com, thehackernews.com and therecord.media did not resolve from the cloud environment (network allowlist), so only search snippets were available for most sources. Only the Anthropic item was opened and confirmed; items marked unverified may fall outside the window. No X posts surfaced. No prompt injection was observed in sources.
