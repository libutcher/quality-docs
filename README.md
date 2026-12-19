# quality-docs

`quality-docs` is a collection of agent review skills I created to experiment with making my editorial expertise as a staff-level technical writer repeatable for AI-assisted developer documentation. 

I created these skills with two goals in mind:

1. To help technical writers work faster while preserving their human voice. As AI accelerates engineering work, it's become harder to have adequate time for peer review. Catching major structural and fact-checking issues early helps writers avoid time-consuming revisions just before deadline.

2. To help non-writers generate drafts informed by technical writing best practices. AI often creates poorly organized documentation that can be difficult for human readers to parse and sometimes includes claims not backed by facts. The review skills can be applied to generated drafts to improve logic, organization, consistency, and clarity, and to identify unsupported security and privacy claims.

## Available now

### Structural review

Use the [structural-review skill](structural-review/SKILL.md) to check the following:

- Clear, consistent language
- Parallel steps, lists, and headings
- Logically nested headings that help the user to understand the content
- Meaningful link text
- Information in images and diagrams also available in text
- Active voice that doesn't hide who or what is taking the action
- Unnecessary jargon that could be replaced with plain language
- Long sentences that combine distinct ideas
- Whether the organization of the article suits the content type (for example, task-oriented documentation leads with what the user can do, while reference and conceptual docs begin by describing the product)
- Whether the organization follows a logical order and meets the user's needs, introducing complexity progressively at the appropriate time
- Whether the user has what they need before starting and knows how to tell when they've succeeded
- Whether the workflow described is complete, flagging unexplained transitions, missing information, ideas introduced but never explained, and areas where the user could get stuck
- Examples make sense and are introduced at the appropriate moment
- Any duplication that can be removed or overexplanation that could be simplified

The skill prioritizes fixes that meaningfully impact the reader, and suggests the smallest possible change. It's designed to avoid smoothing the author's original voice and ask questions instead of inventing facts.

#### Output

The skill provides a verdict about whether the draft is ready to progress, shares what works well about the current draft first, then outputs a list of prioritized fixes. The fixes can include at most five "fix first" items, followed by a secondary list of "fix next" items, followed by information that may need further verification.

#### Limitations 

The skill is meant to provide a high-level structural review to catch major issues early in the drafting process. It shouldn't be used as a substitute for a style linter. While it may also catch style and grammar issues, it's designed to focus on organization and clarity.

### Security claims review

Use the [security-claims-review skill](security-claims-review/SKILL.md) to check the security, privacy, and data-handling claims in a documentation draft.

It finds every claim about encryption, access, data handling, privacy, compliance, and guarantees, and checks each one against sources you choose. Each claim gets a status: Supported, Partly supported, Contradicted, Unsupported, or Not checked. Supported claims come with the source passage that backs them, and open questions are written so you can send them straight to your security team.

## Install and use

Copy a skill's directory into your agent's skills location. For example, from a local clone of this repository, install both skills for personal use in Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -R structural-review security-claims-review ~/.claude/skills/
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

This repository currently contains **two skills**. Future independent skills may cover technical accuracy and style and voice, as well as other content types.

## Contributing

Suggestions, examples, and reports of missed issues or unhelpful feedback are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
