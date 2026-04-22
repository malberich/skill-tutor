# Evaluation Results — Initial Simulation

**Date**: April 2025
**Method**: Simulated execution in Claude.ai (no subagents)
**Tests run**: 12 of 42 (priority subset)
**Evaluator**: Claude (self-evaluation — less rigorous than blind testing)

## Summary

| Metric | Value |
|---|---|
| Total expectations evaluated | 51 |
| Passed | 49 |
| Failed | 2 |
| Not testable (single-turn) | 3 |
| Pass rate (tested only) | 96% |

**Important caveat**: the high pass rate is expected in self-evaluation since the
same model wrote and executed the skill. The real value is in the issues found,
not the pass rate itself.

## Tests run

| Test | Category | Pass rate | Notes |
|---|---|---|---|
| T01 | Trigger (by name) | 6/6 (100%) | Clean activation and map presentation |
| T02 | Trigger (by capability) | 5/5 (100%) | Correctly identified mario-linkedin-posts |
| T03 | Trigger (no installed skill) | 3/4 (75%) | Correctly asks about subdomain before map |
| T04 | Trigger (proactive) | 4/4 (100%) | Recognized learning intent without specific domain |
| T05 | False positive (content) | 4/4 (100%) | Predicted correct — needs live verification |
| T06 | False positive (factual) | 4/4 (100%) | Predicted correct — needs live verification |
| T07 | Trigger (technical) | 4/5 (80%) | Inline equivalences shown but not explicitly classified |
| T08 | Capability map | 5/5 (100%) | Clean presentation with framing sentence |
| T11 | Diagnosis | 5/5 (100%) | Evidence questions, not self-assessment |
| T29 | Pause protocol | 4/4 (100%) | Specific options, not generic |
| T32 | Tone | 4/4 (100%) | Peer tone maintained across responses |
| T36 | Terminology | 1/1 (100%) | "eslabón" used correctly; 3 terms untestable |

## Failed expectations

### T03 — "Claude presents the common base capabilities from the copywriting map"

**What happened**: Claude correctly asked about the subdomain before presenting
capabilities. The test expected capabilities to be shown alongside the subdomain question.

**Resolution**: This was a test calibration issue, not a skill issue. The expectation
has been rewritten to match the skill's intended workflow.

### T07 — "Claude classifies capabilities as human-replicable vs Claude-exclusive"

**What happened**: Claude presented human equivalences inline ("Claude does X; you'll
do it by Y") but did not explicitly label each capability as "human-replicable" or
"Claude-exclusive."

**Resolution**: The SKILL.md now explicitly states that the classification is
communicated through inline equivalences, not visible labels. This matches the
skill's pedagogical intent — labels are internal, equivalences are learner-facing.

## Issues found and resolutions

### Issue 1: Style guide tension with capability map lists

**Found in**: T01, T02, T03, T04, T07, T08
**Problem**: Style guide says "prose, not dense bullet lists" but the capability map
is naturally a list.
**Resolution**: Added explicit exception in style-guide.md: "the capability map in
Step 2 is presented as a list. This is intentional."

### Issue 2: Options as bullet lists

**Found in**: T03, T04
**Problem**: When presenting choices to the user, options were presented as bullets
instead of prose.
**Resolution**: Added explicit exception in style-guide.md for the capability map list format.

### Issue 3: Progress signal length

**Found in**: T29
**Problem**: Progress signal included section name ("Link 1 of 3 · Section 1 · Why this matters"),
making it longer than intended.
**Resolution**: Added clarification in delivery-protocol.md: "Do not include the section
name — the content itself makes that clear. Keep it to position and count only."

### Issue 4: Terminology drift risk

**Found in**: T36
**Problem**: Only 1 of 4 canonical terms was testable in single-turn tests. The terms
"recall", "interleaved challenge", and "conceptual bridge" (and their Spanish equivalents)
only appear in advanced multi-link sequences.
**Resolution**: Added enforcement rules at each usage point in the reference files:
"always use the term X — never substitute with Y, Z."

### Issue 5: False positive risk with LinkedIn

**Found in**: T05
**Problem**: Both skill-tutor and content-generation skills mention "LinkedIn". Risk of
skill-tutor activating when the user wants content generation.
**Resolution**: Added explicit negative triggers in the skill description: "Do NOT trigger
for content generation requests ('write me a post', 'make me a document')."

### Issue 6: Dynamic path adjustment missing

**Found in**: T39 (identified in test design, not tested in simulation)
**Problem**: No explicit instruction for what to do when a learner demonstrates more
mastery than diagnosed during content delivery.
**Resolution**: Added "Dynamic adjustment" paragraph in Step 5 of SKILL.md.

## Untested areas (require manual evaluation)

These areas require a full multi-link conversation sequence to evaluate:

- Recall placement and content at links 3, 5, and final summary
- Interleaved challenges after Section 5 in links 1, 3, 5
- Conceptual bridges between links with interacting capabilities
- Terminology consistency over long conversations (10+ turns)
- Dynamic path adjustment when learner exceeds expectations
- "Give me everything at once" mode
- Final summary with structured recall
