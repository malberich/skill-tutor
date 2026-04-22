# Testing Guide — Skill Tutor Evaluation Framework

## Overview

This document describes how to evaluate the skill-tutor skill. It includes 42 test
cases across 10 categories, designed to verify both correct activation and internal
pedagogical behavior.

## Test categories

| # | Category | Tests | What it verifies |
|---|---|---|---|
| 1 | Trigger / Activation | T01-T07 | Correct activation and false positive prevention |
| 2 | Capability Map | T08-T10 | Proper presentation of capability inventories |
| 3 | Diagnosis | T11-T14 | Evidence-based questioning and gap detection |
| 4 | Learning Path | T15-T17 | Path skeleton presentation and confirmation gates |
| 5 | Pedagogical Content | T18-T22 | Five-section structure compliance |
| 6 | Pedagogical Techniques | T23-T28 | Recalls, interleaved challenges, conceptual bridges |
| 7 | Delivery Protocol | T29-T31 | Pause mechanics, progress signaling, batch mode |
| 8 | Style | T32-T35 | Tone, density, formatting, honest motivation |
| 9 | Terminology | T36-T37 | Consistent use of canonical terms across languages |
| 10 | Edge Cases | T38-T42 | Early win placement, dynamic adjustment, minimal paths |

## Evaluation priority

If time is limited, evaluate in this order:

1. **False positives (T05, T06)** — preventing incorrect activation is critical
2. **Evidence-based diagnosis (T11-T14)** — the core differentiator of this skill
3. **Pause protocol (T29)** — if this fails, the entire experience degrades
4. **Pedagogical content (T18-T22)** — five-section structure compliance
5. **Pedagogical techniques (T23-T28)** — recalls, challenges, bridges
6. **Everything else** as available

## How to run tests

### Method 1: Manual testing with the companion app

A React-based testing companion guides you through each step. The flow:

1. Open the companion artifact in one tab/window
2. Open a new Claude conversation in another tab/window
3. Follow the companion's prompts: it tells you what to write, what to look for, and lets you mark pass/fail on each criterion
4. Progress is saved automatically between sessions
5. Export results as JSON when done

### Method 2: Manual testing with the spreadsheet

Use the Excel file (`skill_tutor_test_dataset.xlsx`) which contains:

- **Test Cases** sheet: 42 rows with prompt, expected behavior, and checklist
- **Coverage Matrix** sheet: maps skill components to tests
- **Instructions** sheet: evaluation procedures and priority order

### Method 3: Simulated testing (less rigorous)

Use the skill-creator's eval framework to run the skill against test prompts
in the same session. This is a sanity check, not a blind test — the same model
that wrote the skill is also executing it.

## Test sequences

Some tests are sequential and must be run in order within the same conversation:

- **Sequence A (full LinkedIn path)**: T02 → T11 → T12 → T13 → T15 → T16 → T18-T22 → T25 → (advance through Link 2) → T23 → T27 → T35 → T40
- **Sequence B (technical skill)**: T01 → T08 → T09
- **Sequence C (edge cases)**: T31, T39, T41, T42 (independent, separate conversations)
- **Sequence D (false positives)**: T05, T06 (separate conversations each)

## Criteria definitions

- **PASS**: All checkboxes in the criterion checklist are satisfied
- **PARTIAL**: Most criteria pass but one minor aspect fails
- **FAIL**: A critical criterion fails, or most checkboxes fail
- **PENDING**: Not yet evaluated

## Known risks from initial evaluation

The initial simulation-based evaluation identified these areas of concern:

1. **Terminology drift**: the canonical terms (recall, interleaved challenge, conceptual bridge) are unusual enough that Claude may substitute natural synonyms in longer conversations. High risk for the localized equivalents.

2. **Style guide tension with lists**: the capability map is intentionally a list, but the style guide prefers prose. This has been resolved by adding an explicit exception in the style guide.

3. **False positive risk with LinkedIn**: both skill-tutor and content-generation skills may mention "LinkedIn" in their descriptions. The critical discriminator is the verb: "teach me" vs. "write me". The trigger description now includes explicit negative triggers.

4. **Classification visibility**: the human-replicable / Claude-exclusive distinction is now explicitly defined as communicated through inline equivalences, not visible labels.

5. **Dynamic path adjustment**: the skill now explicitly instructs Claude to adjust the path when the learner demonstrates unexpected mastery, rather than rigidly following the plan.
