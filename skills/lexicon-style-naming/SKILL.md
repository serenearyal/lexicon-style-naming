---
name: lexicon-style-naming
description: Run a Lexicon Branding-style naming sprint for a product or company - parallel creative teams (one blind), volume generation with judgment banned, sound-symbolism scoring, and trademark/app-store/linguistic screens. Use when the user wants brand names, a product rename, a company name, or naming help.
---

# Naming Sprint

Run the process the great naming firms use, not a one-shot brainstorm. The
method is modeled on Lexicon Branding (Pentium, BlackBerry, Swiffer, Sonos,
Azure, Windsurf): quality comes from PROCESS - volume, blind teams, deferred
judgment, and separate screens - not from a clever first pass.

Read `references/lexicon-principles.md` and `references/sound-symbolism.md`
before Phase 1. They are the taste this skill runs on.

**Cost warning to give the user up front:** a full sprint spawns 6+ subagents
and generates 500+ candidates. Offer a "quick" variant (2 generation agents,
no screens) if they want something lighter.

## Hard rules (violating these reproduces the failure this skill exists to prevent)

1. NEVER generate and judge in the same pass. Generation agents are told
   judgment is banned. Only the scoring phase judges.
2. The blind team must stay blind. Its prompt contains feelings and images
   only - no product, no category, no client.
3. Screens report risk PRICES, not verdicts. CAUTION is a cost estimate, not
   a kill. Only same-class live trademarks in the same market are true blocks.
4. Descriptive names lose. If the user's current name describes the function
   (VerbNoun, CategoryTool), say so plainly - it is the ReadyMop pattern.
5. Do not do this solo. If subagents are unavailable, tell the user the
   result will be a weaker single-pass approximation.

## Phase 0 - Diagnostic (main agent, no subagents)

Answer Lexicon's Diamond in a few lines each, from the user's brief (ask at
most 2-3 questions in ONE message if genuinely missing):
- What does winning look like? What do we have to win with?
- What do we need to win? What do we need to say?
- THE FEELING: what emotional moment must the name bottle? (BlackBerry was
  named to calm email stress, not to describe email.) This line drives
  everything downstream.
- BAN LIST: every literal category word (the product's "mop" words). These
  are style bans for generation, given openly - not concealment.

## Phase 1 - Generation fleet (parallel subagents, judgment banned)

Spawn 4 agents IN PARALLEL using the templates in
`references/team-prompts.md`, each returning 120-180 candidates:
- Team A (informed): full brief + feeling + ban list.
- Team B (competitor frame): "you are naming this product for [famous
  competitor]" - shifts the register.
- Team C (blind): feelings and images ONLY. No product info at all.
- Team D (morpheme matrix): the Vercel method - prefixes x suffixes keyed to
  3-5 attributes; coinages with glosses.

Save each returned list to a file (scratchpad or temp dir) - the scoring
agent reads files, not your context.

## Phase 2 - Scoring (one subagent per product)

Spawn a fresh evaluator agent with the file paths and the rubric in
`references/scoring-rubric.md`. It returns: TOP 25 ranked (story, sound
logic, risks, source team), 5 KILLED DARLINGS (comfortable names a client
would wrongly pick), and CONVERGENCE (names 2+ teams produced independently
- the strongest signal in the sprint).

## Phase 3 - Screening (one subagent)

You curate the top 25 down to 8-9 finalists (keep metaphor-family diversity;
drop generic-word trademark dead-ends). Spawn a screening agent with
`references/screening-checklist.md`: 12-language linguistic pass, app-store
and trademark search, `dig` domain checks. It grades CLEAR / CAUTION /
BLOCKED with specifics.

## Phase 4 - Curation (main agent - this is your judgment, not an agent's)

Present 4-6 finalists. For each: the small story, the sound logic, the
screen price. Then:
- Apply the COMPETITOR TEST out loud: "your rival just launched under this
  name - does it sting?"
- Flag the courage pick and say why discomfort is the signal ("if your team
  is comfortable with a name, you probably don't have the right name yet").
- Practical notes: the subtitle carries search keywords, never the name
  (Impossible Burger pattern); a growing product should not rename
  mid-momentum - hold the name for an inflection point; domains barely
  matter (a domain is "just an area code" - prefix it, .ai it, or buy it).
- If a loved name screens dirty, offer the respelling tradition (Febreze,
  Braze) and a targeted deep-dive on its one specific collision before
  accepting a batch grade.

Close with next steps: formal trademark pull on the winner, domain
acquisition path, wordmark mockup.
