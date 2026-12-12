# quality-docs

Find the issues that keep developers from succeeding with your documentation, from missing steps to confusing explanations and misleading examples.

**quality-docs** is a growing collection of independent agent skills informed by the editorial practices of a staff-level technical writer specializing in developer documentation. Use each skill on its own to get focused feedback without adopting an entire workflow.

## Available now

### Structural review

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

### Security claims review

Use the [security-claims-review skill](security-claims-review/SKILL.md) to check the security, privacy, and data-handling claims in a documentation draft.

It finds every claim about encryption, access, data handling, privacy, compliance, and guarantees, and checks each one against sources you choose. Each claim gets a status: Supported, Partly supported, Contradicted, Unsupported, or Not checked. Supported claims come with the source passage that backs them, and open questions are written so you can send them straight to your security team.

### Docs drafting

Use the [docs-drafting skill](docs-drafting/SKILL.md) to write or update developer documentation from a ticket, a spec, screenshots, or code.

It gathers your sources, shows you a plan and the questions its sources can't answer, and then drafts the page to your style guide. It uses exact UI labels from screenshots, leaves out facts nobody has confirmed, and hands back notes on its sources, open questions, check results, and what to test in the product. It stops at a local draft, so committing and opening a pull request stay with you.

## Install and use

Copy a skill's directory into your agent's skills location. For example, from a local clone of this repository, install all three skills for personal use in Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -R structural-review security-claims-review docs-drafting ~/.claude/skills/
```

To use a skill only in one project, copy its directory into that project's `.claude/skills/` instead.

### Use structural review

Ask your agent:

> Review this draft using the structural-review skill. Focus on what could prevent a developer from understanding the page or completing the task. Don't rewrite the whole document.

You can paste the draft, or give the agent a file path, a URL, several pages, or a pull request that changes documentation.

To apply your project's style guide, name it in your request or keep it in the repository that contains the docs, for example as `STYLE.md`, as editorial conventions in `CONTRIBUTING.md`, or as a Vale configuration. The skill looks for one before it reviews and names the guide it applied at the top of the review. Without one, it uses the [Google developer documentation style guide](https://developers.google.com/style/) as a general reference. To apply the same guide to every review, name it in your agent's standing instructions, such as `CLAUDE.md` or `AGENTS.md`.

### Use security claims review

Ask your agent:

> Check the security claims in this draft using the security-claims-review skill.

Tell the skill which sources count as authoritative, in any of these ways:

- Name them in your request.
- List them in a `security-sources.md` file in the repository that contains the docs. To start, copy [`sources-template.md`](security-claims-review/sources-template.md).
- List them in your agent's standing instructions, such as `CLAUDE.md` or `AGENTS.md`.

A source can be a link, a file or folder in the repository, or a location in a connected app such as Notion, Confluence, or Google Drive. The skill can search an app only if your agent is connected to it. Without any of these, the skill searches whatever it can reach and says so at the top of the review.

### Use docs drafting

Ask your agent, for example:

> Update the webhooks guide for ticket DOCS-123 using the docs-drafting skill.

The skill stops to show its plan and questions before it drafts. To skip that step, say so, for example "Just draft it." It still leaves out anything it can't confirm and lists it in its notes.

Tell the skill where to find information, in any of these ways:

- Name sources in your request, such as a ticket key, a spec link, or attached screenshots.
- List them in a `drafting-sources.md` file in the repository that contains the docs. To start, copy [`sources-template.md`](docs-drafting/sources-template.md). Organize it by the question each source answers, such as product behavior, UI labels, and terms, and list internal names with the customer-facing terms to use instead.
- List them in your agent's standing instructions, such as `CLAUDE.md` or `AGENTS.md`.

The skill finds your style guide the same way structural review does.

### If your agent doesn't find a skill

Skill discovery and installation paths vary by agent. If your agent doesn't recognize a skill, point it to that skill's `SKILL.md` file. Avoid installing conflicting versions with the same skill name.

## Review principles

The skills are designed to support, not replace, a technical writer's judgment.

- **Start with the reader.** Evaluate the documentation against the reader's goal, not a preferred template.
- **Find meaningful problems.** Prioritize missing steps, confusing explanations, contradictions, and misleading examples over cosmetic edits.
- **Preserve the author's voice.** Suggest the smallest useful change for each issue.
- **Don't invent product facts.** Identify what needs confirmation from an implementation or subject matter expert.
- **Use standards thoughtfully.** Respect project-specific guidance; use frameworks such as [Diátaxis](https://diataxis.fr/) to inform decisions, not dictate them.

## Try the example

To try structural review, review the intentionally flawed [webhook guide](examples/webhooks-before.md) with it. Give your agent only the skill and draft; then compare its feedback with the [expected findings and evaluation rubric](examples/webhooks-expected-findings.md).

## More skills

This repository currently contains **three skills**. Future independent skills may cover technical accuracy and style and voice, as well as other content types.

## Contributing

Suggestions, examples, and reports of missed issues or unhelpful feedback are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
