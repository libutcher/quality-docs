# Drafting sources

Copy this file into the repository that contains your docs, at the root or in a `docs` folder, and name it `drafting-sources.md`. The docs-drafting skill reads it to learn where to find information and which source to trust for each kind of question. Replace the examples with your own, and delete any section you don't need.

A source can be a link, a file or folder in the repository, or a location in a connected app such as Jira, Notion, Confluence, or Google Drive. The skill can use an app only if your agent is connected to it.

## Requests and scope

Where requests for docs changes live.

- Jira project `DOCS`: one ticket per change, with screenshots attached

## Product behavior

What a feature does, its limits, and who can use it.

- The ticket's description, comments, and linked issues
- Notion teamspace "Product specs"
- Confluence space `ENG`: technical design documents

## UI labels and steps

- Screenshots attached to the ticket. Captures of the current product take priority over designs.

## Existing docs

- `content/`: published pages
- `content/snippets/`: shared text that appears on several pages

## Style guide

- `STYLE.md`

## Terms

Internal names, and the customer-facing terms to use instead.

- Project Lantern: audit logs
- Hawkeye: activity reports

## Repository conventions

- `AGENTS.md`: build, lint, and preview commands

## Not authoritative

Sources the skill must not rely on, even if it finds them.

- Figma files: they show designs, not the shipped product
- Slack messages and meeting notes

## Who to ask

- Product behavior: the ticket's reporter
- Docs and style: the #docs-help channel on Slack
