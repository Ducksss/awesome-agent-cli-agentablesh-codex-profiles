# Contributing

Thank you for your interest in contributing.

## Adding a tool

Before submitting, ask yourself:

1. **Is it the best tool for that capability?** We don't list alternatives — we pick one per job.
2. **Is it truly cross-platform?** macOS + Linux at minimum, Windows strongly preferred.
3. **Is it CLI-first?** Not a GUI app that happens to have a CLI flag.
4. **Does it produce structured output?** JSON, CSV, or at least predictable parseable text.
5. **Is it actively maintained?** Check the last release date and commit activity.
6. **Is it agent-suitable?** Can it run non-interactively, with no prompts, inside a script?
7. **Is it non-redundant?** Does an existing entry already cover this capability?

If the answer to any of these is "no", the tool probably doesn't belong here.

## How to submit

1. Fork this repository
2. Add the tool to the appropriate category in `README.md`
3. Use this format:

```
| [toolname](https://github.com/org/repo) | One-sentence description. What makes it agent-friendly specifically. |
```

4. Open a pull request with:
   - The tool name
   - Why it belongs (which capability gap does it fill?)
   - Evidence of cross-platform support
   - Evidence of structured / machine-readable output

## Style

- Keep descriptions to one or two sentences
- Lead with what the tool **does**, then what makes it agent-friendly
- Use the canonical project link (GitHub preferred)
- No hype, no superlatives, no marketing language
- Mention specific flags or output modes that matter for automation

## Proposing a removal

If you think a listed tool should be removed (abandoned, superseded, or no longer agent-suitable), open an issue explaining why.

## Proposing a new category

Categories represent **capabilities**, not technology domains. If you think a new capability category is needed, open an issue first to discuss.
