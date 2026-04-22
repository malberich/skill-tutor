# Skill Tutor

A Claude skill that transforms any other Claude skill — or any domain — into a personalized human learning path.

When you ask "how can I learn to do X on my own?", this skill diagnoses what you already know, identifies real gaps, builds a learning path calibrated to your starting point, and delivers pedagogical content link by link with spaced repetition, interleaved challenges, and conceptual bridges.

## Installation

### Claude.ai (web / desktop)

1. Download this repo as ZIP (Code → Download ZIP)
2. Go to **Customize → Skills → "+" → Create skill**
3. Upload the ZIP

### Claude Code

```bash
gh skill install your-username/skill-tutor
```

Or manually:

```bash
git clone https://github.com/your-username/skill-tutor.git
cp -r skill-tutor ~/.claude/skills/skill-tutor
```

### API

See the [Skills API quickstart](https://docs.anthropic.com/en/docs/agents-and-tools/skills) for integration via the Anthropic API.

## What it does

1. **Identifies the target** — finds the relevant installed skill or domain
2. **Maps the capabilities** — extracts every atomic capability needed to replicate the result
3. **Diagnoses the learner** — uses evidence-based questions (not self-assessment) to find real gaps
4. **Builds a learning path** — presents a skeleton with time estimates and early wins
5. **Delivers content** — link by link, using a five-section structure with recalls, interleaved challenges, and conceptual bridges

## Key design decisions

- **Evidence-based diagnosis**: asks "have you ever...?" not "do you know X?" — because people are unreliable judges of their own competence
- **Conversational pacing**: one content block at a time with specific continuation options
- **Spaced repetition**: recalls at increasing intervals (links 3, 5, and final summary)
- **Interleaved challenges**: optional cross-link questions that activate retrieval and transfer
- **Conceptual bridges**: explicit connections between capabilities that combine into larger frameworks
- **Dynamic adjustment**: if the learner shows more mastery than expected, the path adapts

## Structure

```
skill-tutor/
├── SKILL.md                              # Entry point
├── LICENSE.txt                           # MIT
├── README.md
├── .gitignore
├── references/                           # Claude loads on demand
│   ├── delivery-protocol.md
│   ├── pedagogical-structure.md
│   ├── style-guide.md
│   └── bloom-guide.md
├── docs/                                 # Human-facing documentation
│   ├── testing-guide.md
│   └── eval-results.md
└── evals/                                # Test suite (not loaded by Claude)
    ├── evals.json                        # 42 tests, skill-creator format
    └── skill_tutor_test_dataset.xlsx     # Same tests as spreadsheet
```

## Terminology

Fixed terms across languages — the skill enforces these consistently:

| English | Spanish |
|---|---|
| link | eslabón |
| recall | recuerdo |
| interleaved challenge | reto intercalado |
| conceptual bridge | puente conceptual |

## Testing

See `docs/testing-guide.md` for the full evaluation framework: 42 test cases across 10 categories, priority order, and instructions for manual and simulated evaluation.

## License

MIT — see [LICENSE.txt](LICENSE.txt).
