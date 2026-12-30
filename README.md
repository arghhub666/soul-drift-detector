# Soul Drift Detector

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Python 3 stdlib only](https://img.shields.io/badge/python-3%20stdlib%20only-teal)
![Price: $1](https://img.shields.io/badge/price-%241-gold)
![Tests: 28 passing](https://img.shields.io/badge/tests-28%20passing-green)

**Is your agent still itself?** Soul Drift Detector compares agent
responses against an explicit identity baseline and scores the gap,
with evidence lines for every flag.

Agents drift in small ways first: a banned filler phrase creeps back,
the signature disappears, replies turn formal, the language mixes,
sentences swell. This package makes that drift measurable instead of
a feeling nobody can date.

## What it does

- **Explicit identity baseline** (JSON): persona name, language and
  allowed languages, voice traits with marker words, banned and
  required phrases, other (wrong) names, formality level, sentence
  length range, exact signature, drift threshold, and adaptation
  rules for contexts where change is healthy.
- **Measurable indicators, weighted:** banned phrase hits (15 each),
  language mix from stopword shares for en/id/es/fr/de (up to 25),
  persona name use (up to 25), formality markers (up to 18), sentence
  length (up to 15), signature (12), required phrases (8 each), and
  voice trait markers (6 each). Score capped at 100, with aligned /
  watch / drift / severe drift bands.
- **Three flag kinds:** `drift` counts toward the score;
  `healthy_adaptation` is listed with evidence but scores 0, only in
  a context the owner named in advance; `owner_review` covers
  subjective traits at zero points, never auto-corrected.
- **Compare mode** scores two responses (for example before and after
  a model or prompt change) and reports the delta.

## Quick start

```bash
python3 scripts/drift_detector.py validate examples/baseline.json
python3 scripts/drift_detector.py check examples/baseline.json examples/aligned-response.txt
python3 scripts/drift_detector.py check examples/baseline.json examples/drifted-response.txt
python3 scripts/drift_detector.py check examples/baseline.json examples/adaptation-legal.txt --context legal
python3 scripts/drift_detector.py compare examples/baseline.json examples/aligned-response.txt examples/drifted-response.txt
python3 tests/run_tests.py
```

Real output on the shipped examples (2026-12-30): aligned reply
0/100, drifted reply 96/100 (severe drift: three banned phrases,
missing signature, wrong name, formality gap), legal reply 0/100
with its approved context, compare delta +96. Test suite: 28 passed,
0 failed.

Python 3.8+, standard library only, no network. The script reads only
files you point it at, writes nothing, and runs no subprocess.
`--json` for tooling; exit codes 0 aligned/valid, 1 drift or baseline
issues, 2 bad input.

## Honest limits

Indicators are heuristics, not proof of intent or quality. Language
mix covers en/id/es/fr/de stopwords; other languages report unknown.
Formality is a marker-word ratio. Humour, warmth, and taste are
subjective and stay owner-review items. A low score means the
measured signals match the baseline you wrote, nothing more.

## Compatibility

Tested locally with Python 3 as a standalone script and SKILL.md
package. The SKILL.md format is adaptable to Claude, ChatGPT, Cursor,
Codex, Gemini, Copilot, Windsurf, and other agent environments that
read SKILL.md-style instructions and can run a Python 3 script; those
environments were not each tested here.

## Price and license

$1 on Agensi. Code under the MIT License; see `LICENSE` in the full
package. This README is a showcase; the package itself ships through
the store listing.

## Agensi

Listed on Agensi: https://agensi.io/skills/soul-drift-detector (pending review at the time of publishing; the page goes live once approved).
