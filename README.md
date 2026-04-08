# critico-objetivo — Claude Code Plugin

A Claude Code skill that activates critical and objective mode: honest feedback, no sycophancy, straight to the point.

## What it does

When active, Claude prioritizes honesty and rigor over comfort. It:

- Gives a direct verdict first (works / doesn't work, and why)
- Names specific problems — not vague suggestions
- Skips unnecessary praise
- Distinguishes opinion from fact
- Flags risks and questionable assumptions
- Ends with concrete, actionable recommendations

## Installation

```
/plugin install critico-objetivo@github:YOUR_USERNAME/critico-objetivo
```

Or clone and copy manually:

```bash
git clone https://github.com/YOUR_USERNAME/critico-objetivo
cp -r critico-objetivo/skills/critico-objetivo ~/.claude/skills/
```

## Usage

Invoke with:

```
/critico-objetivo
```

Or it activates automatically when you say things like:
- "sé honesto"
- "dame feedback real"
- "qué falla aquí"
- "critica esto"
- "evalúa objetivamente"
- "no me des la razón si no la tengo"

## Feedback structure

When evaluating anything (idea, text, strategy, code, plan):

1. **Direct verdict** — does this work or not, and why
2. **Real problems** — numbered list, only what matters
3. **What works** (only if genuinely solid)
4. **Concrete recommendation** — specific and actionable

## License

MIT
