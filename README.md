# pm-shared-tools

A small, opinionated set of AI skills for product managers. Fork it, adapt it, make it yours.

These are working tools I use in my own practice, with the personal and client-specific bits stripped out. They're built for use with AI assistants that support skills — reusable instructions the assistant loads when the task matches.

## What's in here

```
pm-shared-tools/
├── skills/
│   ├── _template/        # Starting point for your own skills
│   └── <skill-name>/     # One folder per skill, each with a SKILL.md
├── CONTRIBUTING.md
└── LICENSE
```

Each skill is a folder with a `SKILL.md` describing what it does, when it triggers, and how it behaves. Open one and read it — they're plain English.

## How to use these

1. **Fork or clone** this repo.
2. **Copy the skills you want** into your own AI assistant's skills directory, or install the whole thing as a plugin if your setup supports it.
3. **Adapt them.** These are starting points. Edit the instructions to fit how you work, your domain, and your voice.

## A few principles these follow

- **One job per skill.** A skill that does two things does neither well.
- **Triggering lives in the description.** If a skill won't fire when you want it, the description is almost always the fix.
- **Plain English over cleverness.** A skill you can read and edit beats a clever one you can't.

## Contributing

PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Sharp, single-purpose skills with clear descriptions are the bar.

## Licence

MIT — see [LICENSE](LICENSE). Use them, change them, ship them.
