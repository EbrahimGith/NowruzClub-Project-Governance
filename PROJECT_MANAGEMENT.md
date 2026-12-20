# Project Management

[Back to overview](README.md)

## 1. Propose a project

```mermaid
flowchart TD
    A[Open a proposal issue] --> B[Record core team approval]
    B --> C[Reserve the project ID through a merged registry PR]
    C --> D[Add the ID to the proposal]
    D --> E[Authorized admin creates the NWC repository]
    E --> F[Copy the governance template into a branch of your fork]
    F --> G[Complete placeholders and verify setup]
    G --> H[Submit the setup PR for review]
    E --> I[Update the registry URL and status by PR]
```

Open an issue in this governance repository using this template:

```markdown
Title: [Proposal] Project name
Proposed repository slug:
Project ID (after approval and registration):
Purpose / problem:
Expected users:
Initial scope:
Project maintainer and backup:
Public or private:
License / existing open-source dependencies:
Branching strategy: main-only / develop / release-managed
Hosting (if needed):
Key concerns or dependencies:
Definition of done:
```

The team reviews the proposal, agrees on scope and ownership, and records approval in the issue before creating a repository. A shared GitHub Projects board is optional for tracking proposals and active projects.

## 2. Create the repository
After team approval, record the next available ID in the [central registry](PROJECT_REGISTRY.md) through a reviewed PR. Once merged, add the assigned ID to the proposal. An authorized admin then creates the repository in Nowruz Club.

- Use `NWC-0001-project-name` for new repositories. Combine the assigned uppercase NWC ID with a short lowercase slug of letters and digits separated by single hyphens, e.g. `NWC-0001-meeting-banners`.
- Keep existing repository names unless the team approves a rename.
- Update the registry with the repository URL and current status through a follow-up PR.
- Choose public or private visibility deliberately; confirm that forking is permitted before inviting contributors.
- Add a README with purpose, setup instructions, maintainer and contribution rules.
- Choose a license before publishing open-source code; check third-party licenses.
- Document the project branching strategy in its README or `governance/BRANCHING_STRATEGY.md`.
- Enable Issues, assign reviewers and configure branch protection as described in [Governance](GOVERNANCE.md).
- Link the repository to the approved proposal.

## 3. Define issues
Use one issue per feature, bug or meaningful task. Assign an owner when work starts.

```markdown
Title: [Feature / Bug / Task] Short description
Description / expected behavior:
Steps to reproduce (bugs only):
Acceptance criteria:
- [ ] ...
Assignee (if known):
Related issues / dependencies:
```

Suggested labels: `feature`, `bug`, `documentation`, `good-first-issue`.

Suggested workflow: Backlog → In Progress → In Review → Done.

## 4. Choose a branching strategy
| Strategy | Suitable for | Feature PR target | Release flow |
|---|---|---|---|
| Main-only (default) | Small HTML sites and tools | `main` | Tag or publish from `main` |
| Develop | Projects needing integration testing | `develop` | Reviewed PR to `main` |
| Release-managed | Projects needing staged QA | `develop` | `release/*` from `develop`, QA, reviewed PR to `main`, sync release fixes back to `develop` |

Record the chosen strategy, protected branches, PR targets and release process in each repository. All contributors use forks regardless of strategy. Maintainers create official integration/release branches as administrative work, not as a shortcut for unreviewed changes.

Deployment is optional: GitHub Pages, Coolify or another platform may be used as appropriate. For hosted services, document deployment, rollback and backup steps.

## 5. Project onboarding and templates
Follow the [starter setup guide](templates/README.md) to copy the full project template. If using individual templates instead, follow the same destination paths. Keep the required root `ONBOARDING.md` as a link to the detailed guide. Store that guide and the branching strategy in `governance/`. Complete the placeholders before inviting contributors. The maintainer keeps onboarding instructions current. Copy issue and PR templates into `.github/` as needed. Link onboarding from the project README. Never include actual secrets.
