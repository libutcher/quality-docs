# quality-docs

Find the issues that keep developers from succeeding with your documentation, from missing steps to confusing explanations and misleading examples.

**quality-docs** is a growing collection of independent agent skills informed by the editorial practices of a staff-level technical writer specializing in developer documentation. Use each skill on its own to get focused feedback without adopting an entire workflow.

## Available now: Structural review

Use the [structural-review skill](structural-review/SKILL.md) to review drafts before peer or subject matter expert review, or to improve existing documentation.

It checks whether:

- The content meets the reader's needs, matches their level of knowledge, and serves its intended purpose.
- Information follows the reader's workflow or information-seeking path, introducing concepts and complexity when they're needed.
- Developers have the prerequisites, instructions, examples, and verification steps they need to succeed.
- Explanations, terminology, and examples are clear, consistent, and free of contradictions or misleading information.
- Headings, links, and instructions are easy to scan, navigate, and understand.
- Language is plain, direct, and precise, using active voice when it helps readers understand who takes each action.
- Task-oriented introductions show developers what they can accomplish and why it matters, rather than leading with product capabilities.
- Unnecessary explanations, repetition, and complexity are removed without sacrificing understanding.

The skill prioritizes problems that could confuse or block developers. It suggests focused fixes, preserves the author's voice, and turns unverified technical details into questions rather than guesses.

## Install and use

Copy the `structural-review` directory into your agent's skills location. For example, from a local clone of this repository, install it for personal use in Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -R structural-review ~/.claude/skills/
```

To use it only in one project, copy the directory into that project's `.claude/skills/` instead.

Then ask your agent:

> Review this draft using the structural-review skill. Focus on what could prevent a developer from understanding the page or completing the task. Don't rewrite the whole document.

You can paste the draft, or give the agent a file path, a URL, several pages, or a pull request that changes documentation.

To apply your project's style guide, name it in your request or keep it in the repository that contains the docs, for example as `STYLE.md`, as editorial conventions in `CONTRIBUTING.md`, or as a Vale configuration. The skill looks for one before it reviews and names the guide it applied at the top of the review. Without one, it uses the [Google developer documentation style guide](https://developers.google.com/style/) as a general reference. To apply the same guide to every review, name it in your agent's standing instructions, such as `CLAUDE.md` or `AGENTS.md`.

Skill discovery and installation paths vary by agent. If your agent doesn't recognize the skill, point it to [`structural-review/SKILL.md`](structural-review/SKILL.md). Avoid installing conflicting versions with the same skill name.

## Review principles

The skills are designed to support, not replace, a technical writer's judgment.

- **Start with the reader.** Evaluate the documentation against the reader's goal, not a preferred template.
- **Find meaningful problems.** Prioritize missing steps, confusing explanations, contradictions, and misleading examples over cosmetic edits.
- **Preserve the author's voice.** Suggest the smallest useful change for each issue.
- **Don't invent product facts.** Identify what needs confirmation from an implementation or subject matter expert.
- **Use standards thoughtfully.** Respect project-specific guidance; use frameworks such as [Diátaxis](https://diataxis.fr/) to inform decisions, not dictate them.

## Try the example

Review the intentionally flawed [webhook guide](examples/webhooks-before.md) using the structural-review skill. Give your agent only the skill and draft; then compare its feedback with the [expected findings and evaluation rubric](examples/webhooks-expected-findings.md).

## More skills

This repository currently contains **one skill**. Future independent skills may cover technical accuracy, security, and style and voice, as well as other content types.

## Contributing

Suggestions, examples, and reports of missed issues or unhelpful feedback are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
