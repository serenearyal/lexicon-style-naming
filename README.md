# lexicon-style-naming

An agent skill that runs a Lexicon Branding-style naming sprint - the
way the firm that named Pentium, BlackBerry, Swiffer, Sonos, Azure, Vercel,
and Windsurf works - instead of a one-shot brainstorm. (Unofficial; not
affiliated with Lexicon Branding - see the disclaimer below.)

Written in the open [Agent Skills](https://agentskills.io) format (a folder
with a `SKILL.md`), so it loads in Claude Code, the Claude apps, the Claude
Agent SDK, and any other runtime that supports the format. The full
pipeline expects an agent that can spawn parallel subagents, search the
web, and run shell commands; a runtime without those degrades to a
single-pass approximation (the skill says so out loud when that happens).

The method is modeled on Lexicon's public record: parallel
small creative teams (one kept deliberately blind to the product), volume
generation with judgment banned, sound-symbolism-aware scoring, and
separate linguistic/trademark/app-store screens that price risk instead of
vetoing names.

## What it does

```
/lexicon-style-naming a sleep-recovery app for Apple Watch, currently called SleepStats
```

1. **Diagnostic** - the strategic frame plus the one line that matters:
   what feeling must the name bottle? (BlackBerry was named to calm email
   stress, not to describe email.)
2. **Generation fleet** - four parallel subagent teams produce 500-700
   candidates: an informed team, a competitor-framed team, a blind team
   that never learns the product, and a morpheme-matrix coinage team.
   Judgment is banned during generation.
3. **Scoring** - a fresh evaluator agent cuts to a top 25 against seven
   criteria (small story, metaphorical distance, sound symbolism,
   surprising-but-familiar, discomfort, expansion headroom, collisions),
   plus "killed darlings" and cross-team convergence signals.
4. **Screening** - a screening agent checks 8-9 finalists across 12
   languages, both app stores, trademark records, and domains. Verdicts
   are risk prices: CAUTION is a cost, not a kill.
5. **Curation** - 4-6 finalists with their stories, the competitor test
   ("your rival just launched under this name - does it sting?"), the
   courage pick, and practical rollout advice (the subtitle carries your
   search keywords; the name never should).

**Cost note:** a full sprint spawns 6+ subagents and generates hundreds of
candidates. Expect meaningful token usage. Ask for the quick variant if
you want something lighter.

## Install

**As a plugin** (from your marketplace, if you list it there):

```
/plugin install lexicon-style-naming
```

**Manually** (works everywhere):

```bash
git clone https://github.com/serenearyal/lexicon-style-naming
mkdir -p ~/.claude/skills
ln -s "$(pwd)/lexicon-style-naming/skills/lexicon-style-naming" ~/.claude/skills/lexicon-style-naming
```

Then start a new Claude Code session and run `/lexicon-style-naming <your brief>`.

## What's inside

```
skills/lexicon-style-naming/
  SKILL.md                        # the orchestration playbook
  references/
    lexicon-principles.md         # the seven rules, case studies, what to avoid
    sound-symbolism.md            # the phoneme/structure working table
    team-prompts.md               # the four generation-team prompt templates
    scoring-rubric.md             # the evaluator agent's rubric
    screening-checklist.md        # the linguistic + collision screen spec
```

## Provenance and disclaimer

The principles are distilled from public sources: the New Yorker's "Famous
Names" (John Colapinto, 2011), David Placek's interviews (Lenny's Podcast,
The Hustle, Forbes, UCLA Magazine, CNN), and Lexicon Branding's published
case studies. This project is **not affiliated with, endorsed by, or
connected to Lexicon Branding, Inc.** in any way - it is a fan's
operationalization of their publicly described method. If you need actual
naming work with real trademark clearance, hire professionals (them, for
instance).

The screens this skill runs are search-based prescreens, **not legal
clearance**. Run a formal trademark search with counsel before committing
to a name.

## License

MIT
