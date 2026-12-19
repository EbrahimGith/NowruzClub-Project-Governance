# Nowruz Club project registry

This table records permanent IDs for [approved projects](PROJECT_MANAGEMENT.md). Only merged entries reserve an ID.

| Project ID | Project name | Repository URL | Maintainer(s) | Status |
|---|---|---|---|---|

## Register a project

1. After the core team approves the proposal, a designated maintainer or admin opens a PR from a personal fork. Link the approval issue in the PR.
2. Append a row with the next number after the highest recorded ID, starting at `NWC-0001`. Use four digits, the approved name, `Pending creation` for the URL, maintainer handles and **Approved**. Issue numbers are independent of project IDs.
3. Before merging, check the latest upstream table for duplicates and concurrent allocations. If the ID is taken, update the PR with the next number and obtain review for the change.
4. After repository creation, update the URL and status by PR. Keep ownership and links current. Avoid disclosing private project details in public records. Coordinate redactions with the core team.

## Maintain the record

Use **Approved** while awaiting setup, **Active** during development or maintenance, **On Hold** for paused work and **Archived** for retired projects. Keep retired rows and never reuse IDs. A team-approved rename keeps the same ID. Existing repositories retain their names unless the team approves a change.
