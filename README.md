# quality-docs

`quality-docs` is a collection of agent skills I created to experiment with turning my editorial practices as a staff-level technical writer into repeatable reviews of developer documentation.

I created these skills with two goals in mind:

1. To help technical writers work faster while preserving their human voice. As AI accelerates engineering work, it's become harder to have adequate time for peer review. Catching major structural and fact-checking issues early helps writers avoid time-consuming revisions just before deadline.

2. To help non-writers generate drafts informed by technical writing best practices. AI often creates poorly organized documentation that can be difficult for human readers to parse and sometimes includes claims not backed by facts. The review skills can be applied to generated drafts to improve logic, organization, consistency, and clarity, and to identify unsupported security and privacy claims.

## Install `quality-docs` skills

This repository currently contains two skills: [structural review](#structural-review) and [security claims review](#security-claims-review). 

To use a skill, copy its directory into your agent skills folder.

For example, to install both skills in Claude Code from a local clone of this repository:

```bash
mkdir -p ~/.claude/skills
cp -R structural-review security-claims-review ~/.claude/skills/
```

If you only want to use a skill in a specific project, copy its directory into that project's skills subfolder instead.

## Try the example

To try structural review, review the intentionally flawed [webhook guide](examples/webhooks-before.md) with it. Give your agent only the skill and draft, then compare its feedback with the [expected findings and evaluation rubric](examples/webhooks-expected-findings.md).

## Available skills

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

#### Configuration

The skill can use one style guide as a reference. It identifies which style guide to use in this order of precedence:

1. A guide you name in your request.
2. A guide named in your agent's standing instructions, such as `CLAUDE.md` or `AGENTS.md`.
3. A guide in the repository that contains the docs, such as `STYLE.md`, editorial conventions in `CONTRIBUTING.md`, or a Vale configuration. If the repository has more than one, the skill uses the first in that order.
4. If it finds none of these, the [Google developer documentation style guide](https://developers.google.com/style/), as a general reference.

The skill doesn't combine guides. It names the guide it referenced, and where it found it, at the top of the review.

To apply the same guide to every review, name it in your agent's standing instructions, such as `CLAUDE.md` or `AGENTS.md`.

#### Output

The skill's review includes these sections:

- **Verdict**: Whether the draft is ready, ready after fixes, or needs rework, with a one-sentence explanation.
- **What works well**: Something the draft does particularly well that the author should preserve. The skill omits this section if there's nothing meaningful to note.
- **Fix first**: At most five issues, ordered by how likely they are to block, mislead, or confuse a developer. The skill omits this section if the verdict is Ready.
- **Fix next**: The remaining meaningful issues, grouped by review pass.
- **Missing information**: Questions for a subject matter expert or another authoritative source. The skill flags unverified information rather than inventing facts. It omits this section if nothing needs clarification.

#### Limitations 

The skill is meant to provide a high-level structural review to catch major organizational and clarity issues early in the drafting process. It shouldn't be used as a substitute for a style linter. 

### Security claims review

Use the [security-claims-review skill](security-claims-review/SKILL.md) to check the security, privacy, and data-handling claims in a developer documentation draft.

It finds every claim about encryption, access, data handling, privacy, compliance, and guarantees, and checks each one against sources you choose. 

#### Configuration

Tell the skill which sources count as authoritative in any of these places. Before it reviews, the skill checks all three and uses every source they list. If they disagree about whether a source counts, the place higher in this list takes precedence:

1. Sources you name in your request.
2. A `security-sources.md` file in the repository that contains the docs, at the root or in a `docs` folder. To start, copy [`sources-template.md`](security-claims-review/sources-template.md).
3. Your agent's standing instructions, such as `CLAUDE.md` or `AGENTS.md`, if they list security sources.

If none of these list any sources, the skill falls back to searching the repository and any connected apps. It flags at the top of the review if it uses fallback sources.

A source can be a link, a file or folder in the repository, or a location in a connected app such as Notion, Confluence, or Google Drive. The skill can search an app only if your agent is connected to it. The review always starts by listing the sources the skill searched, how it found each one, and any it couldn't reach.

#### Output

The skill's review includes these sections:

- **Summary**: The overall state of the page's security claims, with the number of claims for each status: supported, partly supported, contradicted, unsupported, or not checked.
- **Fix first**: At most five claims, starting with contradicted claims, followed by the riskiest unsupported and partly supported claims. Each includes the source passage or what the skill searched, and a suggested fix or question to ask. The skill omits this section if no claim needs a fix.
- **All claims**: A table of every claim in page order, with its status based on the supplied sources and the source passage that supports it or the gap.
- **Questions for the security team**: Questions you can send to a security team member or another subject matter expert. The skill omits this section if nothing needs an answer.

#### Limitations 

The skill is limited in scope to the identified security claims and available sources. 

Review the skill before use to check the included claims, how it prioritizes supplied sources, and how it determines when a source supports a claim to make sure it meets your needs. 

## Review principles

- **Start with the reader.** Evaluate the documentation against the reader's needs, not a strict template.
- **Find meaningful problems.** Prioritize missing steps, confusing explanations, contradictions, and misleading examples over cosmetic edits.
- **Preserve the author's voice.** Suggest the smallest useful change for each issue.
- **Don't invent product facts.** Identify what needs confirmation from an authoritative source or subject matter expert.
- **Use standards thoughtfully.** Respect project-specific guidance; use frameworks such as [Diátaxis](https://diataxis.fr/) to inform decisions, not dictate them.

## Contributing

Suggestions, examples, and reports of missed issues or unhelpful feedback are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
