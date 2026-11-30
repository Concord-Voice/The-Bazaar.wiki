A sound pack has two parts in the proposed Bazaar. The listing describes what it contains. The downloadable files carry the sounds. Here is how the project plans to connect them.

## From a creator to a client

| Stage | What the design calls for | Why it matters |
| --- | --- | --- |
| Describe the add-on | The creator submits a manifest for review. The manifest describes the add-on. | Maintainers can review a change to the listing in Git. The add-on files stay outside the repository. |
| Decide what to publish | Automated checks run first. A maintainer reviews the submission before it enters the catalog. | A submitted manifest still needs a publication decision. |
| Deliver the release | A signed edge mirror serves approved downloads. | The client has a designated distribution source for approved content. |
| Check the catalog | The client checks the catalog signature before installation. | A client should refuse a catalog whose signature it cannot verify. |

These are design steps. The current repository contains no manifest registry, package mirror implementation, or client installer. Its [code-quality workflow](https://github.com/Concord-Voice/The-Bazaar/blob/main/.github/workflows/sonarcloud.yml) checks repository changes. The planned submission checks have yet to ship. See the [technical overview](https://github.com/Concord-Voice/The-Bazaar#technical-overview).

## What a signature can tell you

A catalog signature can help a client check who published the catalog and whether the catalog changed. It cannot establish how much access a bot needs inside a client. That decision belongs to the permissions design. The project has yet to specify an add-on signing format or what authority a bot would use.

Keeping message contents and keys out of an add-on's reach is a design objective. Protecting creator identities and donation destinations also matters. The preliminary [threat model](https://github.com/Concord-Voice/The-Bazaar/blob/main/docs/threat-model.md) records those objectives and the decisions still open.

## What to watch for

When submissions open, look for the published manifest format, review instructions, and installation guide. A README target or a green repository check alone cannot tell you whether a specific add-on passed review.
