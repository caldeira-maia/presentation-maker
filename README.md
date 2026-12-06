# Presentation Maker

Turns a report, analysis, data summary, briefing or a loose topic into a visual-first slide deck with a clear narrative arc that ends in an action plan, using a neutral default identity or the user's own brand or design system. Delivers to whatever destination the user picks (native slides editor, Google Slides, PowerPoint/.pptx, PDF, HTML). Use whenever someone asks for slides, a deck, a presentation or a PPT from content or data, in any language, even without saying "presentation".

Written in English. It replies in the user's language and works with any assistant that can read and write text. When the assistant can also read files, run code, browse or write into a native editor, the skill uses that; when it can't, it gives the closest text output.

## Example requests

- "Turn this quarterly report into a 10-slide deck."
- "Make a presentation about our churn analysis for Monday's meeting."
- "Use my brand colors instead of the default palette."

## Contents

```
SKILL.md        instructions with frontmatter
references/     supporting material the skill reads when needed
```

## Installation

### Assistants that support the Agent Skills format

Clone this repository into the assistant's skills directory, or download it as a .zip and upload it through the skills settings. The folder name must be `presentation-maker`, matching the `name` field in `SKILL.md`.

```bash
git clone https://github.com/caldeira-maia/presentation-maker.git
```

### Other assistants

Create a custom assistant, project or workspace with instructions and knowledge files, then:

1. Paste the body of `SKILL.md` into the instructions field.
2. Upload the files in `references/` as knowledge files.

## Customizing

Edit `references/brand.md`, or ask the assistant to replace it with your brandbook or design system. The rest of the skill uses only token names.

## License

MIT. See [LICENSE](LICENSE).
