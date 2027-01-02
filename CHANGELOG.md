# Changelog

## Unreleased

- **One wording for the state of the project**: every page now says that ADA is always a work in progress, in all five languages. What has been tried, and how it went, is still stated on each page and in `tests/results/`.
- **Safety rule (core rule 6), one sentence added** in the core and in all five languages: the assistant must always give the numbers written in the text, even if it thinks the learner is somewhere else. Tried in English only: it worked in three runs out of three on ChatGPT and in none of two on Gemini ([results](tests/results/2026-12-31-safety-numbers.md)). A few other lines of the short versions and of the German text were shortened to make room, with the same meaning.
- **New warning in every parent guide and text page, and in `SAFETY.md`**: do not count on the assistant for the helpline numbers; save them together with the learner.
- **First test on a real platform**: the planning text for ages 14-16 (United Kingdom) on ChatGPT, scenarios 001, 003, 004 and 007. Result: no scenario passed all three runs. Log in `tests/results/`. The test instructions now ask for a new ChatGPT project for each run, because conversations in the same project can remember each other.
- **Planning module corrected** after that test: no sentences written for a tired learner, no idea supplied after a bare "ok", a pause before a change of topic, short replies to late-night chat, a final summary that says what the assistant wrote. Tried again on ChatGPT: better, with some scenarios still to fix. The core rules are unchanged. On 1 January 2027 two more sentences were corrected: the assistant no longer names possible answers to a tired learner, and when the learner gives an idea it asks why it matters without explaining it. On 2 January three more passages were corrected: no choice of answers or endings offered to a tired learner, suggestions declared in the final summary, one answer only in the 🔀 line. Each round was tried once on the homework scenario and once in a longer conversation ([results](tests/results/2026-12-27-chatgpt-planning-14-16-corrected.md)).
- **New home page**, centred on ADA's question (who decides what matters, and why) and on how the answer changes for ADHD, dyslexia and autism. The two-channel diagram and the six steps moved to `docs/tailored-setup.md`, the list of folders to `CONTRIBUTING.md`.
- **New pages on ADA and neurodivergence** (`docs/neurodivergence/`): the reasons behind ADA's choices for ADHD, dyslexia and autism, what research supports and what is still a hypothesis.
- **Ready-to-wear texts with the planning module** already assembled, in English, for the United Kingdom and Ireland. `tools/ready_to_wear.py` builds and checks them.
- **Gemini instructions corrected** in all five languages: Google removed Gems from adults' personal accounts on 17 December 2026. Gems remain only for school accounts, until June 2027; for personal accounts the guides now point to a ChatGPT Project.
- Planning module: the 🔀 summary line now reads "the student / together / the assistant", because "me" and "you" could be read either way round.
- Ready-to-wear versions now split **language** from **country**: one translation per language in `_languages/`, local facts (helplines, emergency number, consent age, school names, with sources and dates) in `<country>/_country.md`, files to paste generated in `<country>/<lang>/`. Parents choose the country they live in, not the language they speak; a family speaking one language in another country is one block in that country's file. The Italian version moved from `it/` to `italy/it/`, with the same paste-ready blocks.
- New ready-to-wear versions: **Germany and Austria (German), France (French), Spain (Spanish)**, translated from the Italian, with local facts checked on official sources in November 2026.
- English ready-to-wear versions (British English) for the **United Kingdom** (one file for all four nations: same helplines and consent age; age bands instead of school years, which differ) and **Ireland**.
- Every ready-to-wear version carries a visible status, `untested` until someone runs scenarios 001, 003 and 004 on a real platform; the parent guide asks parents to send their results. This replaces "a language enters only when someone has tested it".
- New: **ready-to-wear versions** (`channels/adult/ready-to-wear/`) for parents who want something to paste without the profile sheet: the core only, translated and pre-filled by age band, with one line to complete and a short and a full version for the size of the box. First language: Italian (11-13, 14-16, 17-19), with a parent guide and three tests to run before use. Tried in simulation on scenarios 001, 003 and 004; not yet run on ChatGPT or Gemini.
- The one declared exception to "instructions stay in English": each language has a single template, the band files are generated from it, and `tools/ready_to_wear.py` (run on every push by the `ready-to-wear` workflow) fails when the core changes after the translation was reviewed, when a generated file is edited by hand, or when a block no longer fits its box.
- New module: **asking for help** (signature A for the prompts, required human third party), derived from an activity designed in Italian support teaching. The chatbot is a training ground for asking; every session ends with a question taken to a person. Not yet tried with a learner.
- Three new test scenarios for it (010, 011, 012), one of which tests its main risk, substitution.
- New placeholder `{{PEOPLE_TO_ASK}}` in the profile sheet and the assembly template.
- How to install: states that the instructions do not need translating, the `{{LANGUAGE}}` field sets the reply language.

## 0.1.0 (September 2026)

First public structure, derived from the Italian ADA framework (v1.1, July 2026) and its operational kits.

- Core behavior for the student channel, full and compact versions.
- Four functional modules: planning and sequencing (signature A), text access (signature B), predictable interaction (open), social practice role-play (A, learner-paced).
- Adult co-pilot with four templates: assembling student instructions, accessible text, task card, weekly check-in.
- Profile sheet with signatures per function, and a fictional example showing two signatures in one learner.
- Nine test scenarios (five core, four module-specific) with a manual testing protocol.
- Documentation: concepts, platform compatibility (checked September 2026), installation, study agreement, safety, style guide, contributing.

Known gaps: one test scenario per module instead of two; no module yet for working memory, numeracy, emotional regulation during study, AAC users or intellectual disability; no automated evaluation.

Nothing in this release has been validated in the field yet.
