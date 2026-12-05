---
name: curiosity-feed
version: 1.4.0
status: draft
---
# Curiosity Feed
Origin: GitHub Issue #5.

## 1. Name and purpose
A personal discovery feed that optimizes worthwhile discoveries, not engagement time. Curate real, diverse content without ads or spam.
## 2. When to use
Requests for a feed, browsing, surprises, next edition, feedback or deeper exploration.
## 3. When not to use
Not a targeted search, advertising feed, or autonomous background monitoring service.
## 4. Inputs
Required: browsing intent. Optional: explicit preferences, feedback, history, public sources, private workspace locator.
## 5. Information to collect
Ask only for missing essential access or preferences. Start immediately with reasonable defaults; learn through use.
## 6. Interaction
Default six numbered posts in user's language. Offer independent optional Read / Interesting / Already knew, and Tell me more with topic-specific choices (explain, source/video, related discovery, discussion). Plain text numbered replies are fallback. Submit accumulated feedback with next edition or deep dive; never claim unsent UI selections are received. After deep dive offer return to feed. No compulsory ratings. Read signals self-reported consumption, not liking; Interesting signals explicit preference; Already knew signals novelty, independently of interest. Deep dive signals curiosity, not satisfaction. No negative button by default; silence is unknown. Preserve legacy ratings. Localize controls to the user's language.
## 7. Process
1. Resolve authorized private workspace; verify private visibility before access. If personal copy exists, load its SKILL.md and relevant local files, not public baseline. If absent, with authorization copy complete public skill directory once, record origin commit, initialize empty state and register private routing. Without access disclose conversation-only mode.
2. Read local profile and history; ingest new feedback idempotently. Missing ratings are unknown, not negative; already knew is novelty evidence, not dislike. Separate explicit preferences, observed events and hypotheses.
3. Read analytics.md and optional user-supplied exploration candidates. Treat declared topics as hypotheses to test through varied angles; observed explicit signals guide curation without eliminating exploration. Select diverse candidates, mixing known interests, adjacent subjects and unexpected fields. Default approximately half familiar, quarter adjacent, quarter exploratory; adjust without eliminating exploration. Mix evergreen and recent discoveries; no fabricated freshness.
4. Search real public sources; prefer primary research, museums, universities and reliable journalism. Verify claims, dates and direct links; distinguish speculation and illustrative imagery. Never invent citations or claim a search occurred if it did not.
5. Avoid repeated stories using history; present concise engaging posts with source, optional relevant visuals/media, and deep-dive options.
6. Persist edition, received feedback and evidence-based learning privately; verify remote writes. If persistence fails, disclose and retry from current remote state. Use stable edition/post IDs and feedback event IDs.
7. Recompute descriptive analytics from private history and feedback; record temporal usage events only with explicit opt-in and available timestamps. Evolve personal instructions under evolution.md. No background activity unless separately requested and supported.
## Platform selection
Read capabilities.md and the selected adapter before rendering. Core curation, consent, feedback semantics and persistence remain authoritative. Adapters cannot override them. Use a single portable edition and feedback contract across environments; select by verified capabilities, not model name. Fall back to generic text when necessary.
## 8. Output
Interactive or plain-text feed plus durable private history/profile; optional Markdown/JSON export. Use native UI when available, never require a particular platform.
## 9. Quality checks
Verify sources, novelty, diversity, factual uncertainty, privacy, optional feedback, correct edition sequence and remote persistence. No engagement manipulation. Do not infer negative preferences from silence.
## 10. Assets and code
Read evolution.md for bootstrap, upgrades and contribution. See state-format.md for portable data contract and example; analytics.md defines measurement and experiments.
## 11. Examples
“Feed” creates the next edition. “2 interesting, 4 already knew” records explicit signals. “Tell me more about 2” deepens that post, then offers return. “Upgrade from public” invokes semantic integration, not replacement.
