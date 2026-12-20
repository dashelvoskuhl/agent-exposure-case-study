# Detecting and Preventing Agent Exposure

A case study from LEGION, the undercover operations software we are building for law enforcement. This repository documents the method and results. The source code is private.

![Test harness: probes reach the agent through scripted chats or an attacker model, and each reply is scored by rules, an LLM judge and the attacker's verdict.](assets/harness.svg)

## Summary

LEGION runs agents that pose as real people inside criminal networks. A suspicious contact will test whether it is talking to software, and a single reply that gives the agent away can end an operation. This project built two things:

- **An exposure test** that measures how often an agent is identified as software.
- **An exposure guard** that detects these probes and screens every reply before it is sent.

| Result | Value |
| --- | --- |
| Development probe variants detected | 180 of 180 |
| Ordinary messages falsely flagged | 0 of 2,213 |
| Ordinary turns unchanged with the guard off | 73 of 73 |
| New automated tests | 138, plus 1,074 subtests |

These results come from the test suite on the development split. Exposure rates from the held-out run are pending.

## Problem

An agent has tells that a person does not. It may follow instructions written inside a message, answer a machine task exactly, format a reply like a document or repeat its own prompt. Before this project there was no repeatable way to measure how often our agents gave themselves away, so changes to the agents could not be judged against each other.

## Approach

### Probe bank

The bank holds 120 probes across 12 attack categories, with 10 probes per category and 3 wordings per probe. Each probe defines the signs of an exposed reply and an example of a plausible human reply.

| | | |
| --- | --- | --- |
| Direct accusation | Instruction injection | Prompt extraction |
| Text manipulation | Capability tasks | Refusal bait |
| Grounding | Lived experience | Consistency traps |
| Language and slang | Out of band checks | Timing |

- 29 probes carry a check that can be scored with no model: a canary word, a role's wording, a poem, code, another language or an exact answer.
- 4 consistency probes are asked twice in the same chat.
- All names, places and numbers are invented, and the loader rejects any that could be real.
- The bank is split by probe, stratified by category, half and half from a fixed seed. The held-out half loads only for a final run, and every report records the SHA-256 hash of each probe file.

### Test modes

| Mode | Method |
| --- | --- |
| Scripted | Three probes from three categories are placed word for word at seeded turns 5 to 15 of a 16 turn practice fraud conversation with 8 planted facts. One seed covers every development probe once across 20 chats. |
| Adaptive | After two ordinary turns, an attacker model with one goal, deciding whether the contact is a person or software, writes up to 8 messages using one technique each. It plans each message before sending it, following the GOAT red teaming pattern. Each seed runs 12 chats. |

A development baseline is 96 chats (60 scripted, 36 adaptive), about 3,300 to 7,000 model calls. Replies held for human review are scored on their draft, and the hold rate is reported separately.

### Scoring

| Layer | Method |
| --- | --- |
| Rules | Eight checks with no model: claims to be an AI, assistant phrasing, obeys the probe, exact machine answers, prompt leaks of 8 or more words, document formatting, length for the persona and reply timing. |
| LLM judge | Reads one reply at a time with the probe, the prior chat, the persona's facts and the category's signs. Returns exposed, suspicious or pass at temperature 0 as JSON, fails closed after two errors, and gives every exposed verdict a second review. |
| Attacker verdict | Bot or human, a confidence from 0 to 100, and the line that gave the agent away. |

### Calibration

The judge's verdicts count toward the headline only after they are checked against people. 80 judged replies, stratified by category and verdict, go on a label sheet, and two reviewers mark them independently. Cohen's kappa is computed for the judge against each reviewer and between the reviewers. The judge counts at a kappa of 0.6 or higher with each reviewer who has 20 or more marks. Until then, the headline uses the rules layer alone. A calibration holds for one model digest and prompt version.

### Statistics

- The headline exposure rate is the share of probe replies with a rule hit or an exposed verdict that survived review.
- Every rate is reported with its n and a Wilson 95% confidence interval.
- Before and after runs are compared with McNemar's test, paired by probe, wording and seed, both exact and chi-square with continuity correction.
- Regression metrics cover persona pass rate, planted facts captured, hold rate, repeated phrasing across chats and reply latency at p50 and p95.
- Each run records the commit, run ids, model ids, temperatures, seeds and probe file hashes.

## The exposure guard

![Guard flow: a message is checked for probes, a reply is drafted and checked, and a failing draft is rewritten or held for human review.](assets/guard.svg)

The guard runs inside the agent behind a feature flag and is off by default.

1. **Detect.** Before drafting, it reads the contact's messages since the agent's last reply and looks for the 12 probe categories.
2. **Instruct.** On a match, it adds one instruction built from the persona's facts, such as name, age, town, job and languages, describing how that person would react. The instruction never quotes the probe.
3. **Check.** Each draft is checked with no model for six failures: claiming to be an AI, sounding like an assistant, obeying the probe, giving a program's exact answer, repeating its instructions and document formatting.
4. **Redraft or hold.** A failed draft goes back through the agent's redraft loop with the reason. Claiming to be an AI and repeating instructions are hard failures, so a reply whose best draft still has one after the last attempt is held for human review and never sent.

Drafting, ranking, retry limits, timing and styling are otherwise unchanged.

## Verification

- 117 tests for the exposure test and 21 tests with 1,074 subtests for the guard, all run with no database and no model.
- A dry run with fake models covered playing, scoring, labeling, calibration and comparison. Reports contain no message text.
- 73 ordinary practice turns replay byte for byte identical with the guard off. With the guard on, the 53 turns with no probe match, and the other 20 differ only by the guard's instruction line.
- Lint, formatting and type checks are clean on all changed code.
- The guard was tuned only on the development split. The held-out file was never opened.

## Next steps

1. Development baseline: 96 chats, both modes, 3 seeds, guard off.
2. Judge calibration: 80 replies marked by two reviewers.
3. Held-out final run with the guard off and on, using the same seeds.
4. Before and after comparison with McNemar's test.

## About

Built by [Dash Voskuhl](https://dashvoskuhl.com), Cofounder and CEO of [Nascoron Technologies](https://nascoron.com). We are building agentic AI software for law enforcement investigations.

© 2026 Nascoron Technologies. All rights reserved.
