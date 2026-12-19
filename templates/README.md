# Project templates

## Start a new project

1. Submit the [proposal](PROJECT_PROPOSAL.md). After team approval, [register the project](../PROJECT_REGISTRY.md) and wait for the allocation PR to merge.
2. Have an authorized admin create the organization repository using the [naming and setup rules](../PROJECT_MANAGEMENT.md#2-create-the-repository). Choose visibility, confirm forking, enable Issues and choose a license before publishing open-source code.
3. In a working branch of your personal fork, copy the **contents** of [project-template](project-template/), including hidden files, into the new project root. For example, from this governance checkout on a POSIX system, run `cp -R templates/project-template/. /path/to/new-project/` after checking for conflicting files.
4. Replace `NWC-XXXX` in the root README and onboarding entry point with the assigned ID. Complete all project placeholders, including the proposal link, ownership, setup, tests and branch targets. Leave issue and PR prompts for contributors to fill in.
5. Adapt `src/`, `tests/` and `docs/technical/` to the project. Use `docs/` for general and technical documentation. Maintain [detailed onboarding](project-template/governance/ONBOARDING.md) and the [branching strategy](project-template/governance/BRANCHING_STRATEGY.md) in `governance/`. Keep the root onboarding and contribution files as links to the authoritative guides. GitHub templates live in `.github/`. See [AI resources](project-template/ai/README.md) for optional integrations.
6. Assign reviewers and configure [branch protection](../GOVERNANCE.md). Verify setup and links in the copied project, submit a reviewed PR and update the registry URL and status. Complete onboarding before inviting contributors.

## Individual templates

Use these for selective adoption. When updating a shared template, keep its starter copy in sync.

| Template | Destination | Required |
|---|---|---|
| [Onboarding entry point](project-template/ONBOARDING.md) | `ONBOARDING.md` | Yes |
| [Detailed onboarding](ONBOARDING.md) | `governance/ONBOARDING.md` | Yes |
| [BRANCHING_STRATEGY.md](BRANCHING_STRATEGY.md) | `governance/BRANCHING_STRATEGY.md` | Yes |
| [PROJECT_PROPOSAL.md](PROJECT_PROPOSAL.md) | New issue in governance repository | For new projects |
| [ISSUE_TEMPLATE.md](ISSUE_TEMPLATE.md) | `.github/ISSUE_TEMPLATE/work.md` | Recommended |
| [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md) | `.github/PULL_REQUEST_TEMPLATE.md` | Recommended |

Link onboarding and branching strategy from the project README. Copy templates manually.
