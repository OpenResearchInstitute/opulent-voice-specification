# Opulent Voice Specification

## What the repository contains

Opulent Voice digital communications protocol specification, documentation, and record of work. 

## Governance Plan

Governance roles for this project include:

| Governance Term | Definition or Role |
| --- | --- |
| Chair | Leads the group and ensures decisions are tracked |
| Editor | Drafts and maintains specification documents |
| Observer | Reviews work but cannot propose or merge changes |
| Ratification Vote | Formal approval of a versioned specification |
| Consensus Call | Structured point to assess group agreement |

Roles and Authority Matrix for this project is below:

| Decision or Gate | Who May Approve | Threshold | Evidence in GitHub | Bypass Policy |
| --- | --- | --- | --- | --- |
| Merge normative changes to main (kind of a big deal) | Editor and Chair | at least one Editor and the Chair | required checks pass and it is tagged with the label `normative-change` | Chair can bypass, but this must be documented fully and explicitly in a pull request | 
| Merge to `ip-review` (big step!) | Editors | at least one Editor | the label `normative-change` present and all checks pass | None |
| Start a consensus call | Chair | not applicable | issues in the issue tracker and/or minutes referenced in the pull request | not applicable |
| Record ratification | Chair | this depends on the working group policy from the standards body | tag vX.Y.Z on main with signed `RELEASE.md` and all minutes cited | None |

Summary of the way GitHub sets up Permissions

| GitHub Role | Technical Capabilities | Governance Implications |
| --- | --- | --- |
| Read | View issues, code, discussions | Observer; may be used for legal/public review or candidate on-boarding |
| Triage | Label issues/PRs, manage issues | Can classify proposals and route discussion; useful for editorial gatekeepers |
| Write | Commit code, open PRs, push branches | Contributor; must follow templates, labeling rules, and DCO/CLA compliance |
| Maintain | Merge PRs, manage branches, edit workflow | Maintainer; responsible for enforcing CODEOWNERS, branch protections, and PR readiness |
| Admin | Full access including repo settings | Chair/Editor-in-Chief role; accountable for policy changes, repo-wide configuration, logs |

## How to contribute or propose changes

1. Use lowercase with hyphens for files and folders (for example, `work-items/`, or `release-notes.md`).

2. Structure branches using clear prefixes (an example work item would be `wi/237-auth-headers`, or `release/v1.0.0`)

3. Avoid vague names like new-draft or final-v2, which lose meaning over time.

4. Write an issue, submit a pull request. Leads will help make this as painless as possible. We appreciate your time, energy, and enthusiasm!

### We Suggest These Labels for your Issue and Pull Request Contributions

| Label | Meaning | Implication for a Merge |
| --- | --- | --- |
| normative | Alters conformance or behavior | Requires changelog and formal review |
| editorial | Fixes format or language only | May follow a fast-track merge path |
| awaiting-IP-review | Under patent disclosure or legal review | Merging is blocked until review concludes |
| ready-for-WG-approval | Proposal is stable and awaiting group decision | Requires WG chair or designated threshold signoff |
| blocked | Stalled by dependency, open question, or objection | Cannot proceed until resolved |

## Summary of the specification lifecycle (draft, ratified, archived)

| Proposal | Drafting | Review and Consensus | Ratification | Publication and Maintenance |
| --- | --- | --- | --- | --- |
| A markdown document clearly stating why Opulent Voice is needed and why standardization helps the project. | Specification and Rationale are separate markdown documents. Normative text is in the specification folder in order to clearly separate it from non-normative text. | Decisions are recorded in pull requests in this repository. Minutes from standards committee work will be added to the repository through pull requests. | The approval record format and tag will be `v1.0.0` with major, minor, and patch numbers. | Changelog and errata paths will be listed in the repository README, along with the storage location summaries for major items. | 
