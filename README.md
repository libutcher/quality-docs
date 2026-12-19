# quality-docs

`quality-docs` is a collection of agent skills I created to experiment with turning my editorial practices as a staff-level technical writer into repeatable reviews of developer documentation.

I created these skills with two goals in mind:

1. To help technical writers work faster while preserving their human voice. As AI accelerates engineering work, it's become harder to have adequate time for peer review. Catching major structural and fact-checking issues early helps writers avoid time-consuming revisions just before deadline.

2. To help non-writers generate drafts informed by technical writing best practices. AI often creates poorly organized documentation that can be difficult for human readers to parse and sometimes includes claims not backed by facts. The review skills can be applied to generated drafts to improve logic, organization, consistency, and clarity, and to identify unsupported security and privacy claims.

## Available now

### Structural review

Use the [structural-review skill](structural-review/SKILL.md) to check whether:

- The organization suits the content type (for example, task-oriented documentation leads with what the user can do).
- The content follows a logical order that meets the user's needs and introduces complexity progressively at the appropriate time.
- The user has what they need before starting and knows how to tell when they've succeeded.
- The described workflow is complete, with no unexplained transitions, missing information, ideas introduced but never explained, or areas where the user could get stuck.
- The language is clear, with active voice, consistent terminology, and sentence construction that doesn't hide meaning.
- Examples make sense and are introduced at the appropriate moment.
- Steps, lists, and headings are parallel.
- Headings are logically nested and help the user understand the content.
- Information in images and diagrams is also available in text.
- Link text is meaningful.

The skill prioritizes fixes that meaningfully impact the reader and suggests the smallest possible change to preserve the author's original voice.

#### Output

The skill's review includes these sections:

- **Verdict**: Whether the draft is Ready, Ready after fixes, or Needs rework, with a one-sentence explanation.
- **What works well**: Something the draft does particularly well that the author should preserve. The skill omits this section if there's nothing meaningful to note.
- **Fix first**: At most five issues, ordered by how likely they are to block, mislead, or confuse a developer. The skill omits this section if the verdict is Ready.
- **Fix next**: The remaining meaningful issues, grouped by review pass.
- **Missing information**: Questions for a subject matter expert or another authoritative source. The skill flags unverified information rather than inventing facts. It omits this section if nothing needs clarification.

#### Limitations 

The skill is meant to provide a high-level structural review to catch major organizational and clarity issues early in the drafting process. It shouldn't be used as a substitute for a style linter. 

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
