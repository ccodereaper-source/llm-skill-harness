# LLM Skill Harness

A modular, expandable repository for reusable LLM skills and their supporting knowledge files.

## Current skill

- **Attention & Captivation** — applies the Automaticity Trigger, contrast, association, and related principles to marketing, visual communication, UI/UX, packaging, presentations, and personal branding.

## Repository layout

```
.
├── README.md
├── skills/
│   └── attention-captivation/
│       ├── SKILL.md
│       └── knowledge/
│           └── attention-captivation-reference.md
└── .gitignore
```

## Using the skill

The skill follows the portable `SKILL.md` convention. In an agent or IDE that supports Agent Skills, add this repository or the individual skill directory to the agent's configured skills location. The agent should load `SKILL.md` and then read the referenced knowledge file when the skill activates.

The skill is deliberately separated from its reference material:
- `SKILL.md` contains activation conditions, workflow, and source-fidelity rules.
- `knowledge/attention-captivation-reference.md` contains the supplied reference text.

## Adding more skills

Create a new directory under `skills/`, give it a `SKILL.md` entry point, and place its supporting material in a local `knowledge/` directory. Keep each skill focused and self-contained.
