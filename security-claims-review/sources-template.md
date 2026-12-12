# Security sources

Copy this file into the repository that contains your docs, at the root or in a `docs` folder, and name it `security-sources.md`. The security-claims-review skill reads it to learn which sources can support a security claim. Replace the examples with your own, and delete any section you don't need.

## Authoritative sources

List the sources that can support a security claim, most authoritative first. Say what each one covers. A source can be a link, a file or folder in the repository, or a location in a connected app such as Notion, Confluence, or Google Drive.

- [Security whitepaper](https://example.com/security-whitepaper.pdf): encryption, key management, and data residency
- `docs/security/`: architecture and threat model
- Confluence space `SEC`: security policies
- Notion page "Data retention policy": retention and deletion

## Not authoritative

List sources the skill must not use to support a claim, even if it finds them.

- Slack messages, meeting notes, and tickets
- Design documents for features that haven't shipped

## Who to ask

Say who answers each kind of question, so the review can address its questions to the right people.

- Security: the #security-docs channel on Slack
- Compliance and certifications: the compliance team
