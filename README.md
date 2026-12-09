<!--
SPDX-License-Identifier: Apache-2.0
SPDX-FileCopyrightText: 2026 The Linux Foundation
-->

# .otterdog

[Otterdog](https://github.com/eclipse-csi/otterdog) settings for the
`lfit-otterdoc-poc` GitHub organization: org settings, teams, repos and
branch rules, as code.

To change a setting, open a pull request against
`otterdog/lfit-otterdoc-poc.jsonnet`. The Otterdog webapp posts a plan
of what would change. When the pull request merges, it applies the
change to GitHub.

The LF-wide defaults this file builds on live in
[`otterdog-config`](https://github.com/lfit-otterdoc-poc/otterdog-config).

## Shared pull request checks

The org configuration declares a public `.github` repository to host
shared workflows. Creating the repository does not enable any checks.
The workflow files must exist on its default branch before a ruleset
can require them.

## Starting a new organization

This repo is a GitHub template. To give another organization its own
settings repo, choose **Use this template**, set the owner to the new
organization and name the repo `.otterdog`.

The copy still describes `lfit-otterdoc-poc`. Make these changes in
the copy before you add the organization to Otterdog:

1. Rename `otterdog/lfit-otterdoc-poc.jsonnet` to
   `otterdog/<github-id>.jsonnet`. `<github-id>` is the new
   organization's GitHub login.
2. In that file, set the login in `orgs.newOrg('...')`, and set `name`,
   `description` and `billing_email` under `settings`.
3. Set the team members in `relengMembers`, or change the teams to
   suit the organization.
4. Replace the whole `_repositories` list with every repo the new
   organization has. Otterdog creates each listed repo that does not
   exist and **deletes each existing repo that is not listed**. The
   copied list names this organization's repos; do not keep them.
   `gh repo list <github-id> --limit 1000` prints the current repos.
5. Remove `is_template: true` from the `.otterdog` entry. New
   organizations should copy this repo, not each other.
6. Keep the `import` line unchanged. Every organization uses the same
   path to the LF defaults.
7. Replace organization-specific references to `lfit-otterdoc-poc`
   in the header comment, this README and `AGENTS.md`. Keep both central
   `otterdog-config` URLs in this README unchanged, including the
   "Adding an organization" link below. The central configuration
   repository stays in `lfit-otterdoc-poc`.

Then follow "Adding an organization" in the
[`otterdog-config` README](https://github.com/lfit-otterdoc-poc/otterdog-config#adding-an-organization).
Before anyone runs apply, check that the first plan shows the changes
you expect and nothing else.

## Status

Proof of concept.
