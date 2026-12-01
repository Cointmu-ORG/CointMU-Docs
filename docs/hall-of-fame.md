# Hall of Fame

This page credits the maintainers who build CointMU, the testers who find and report its bugs and security issues, and the contributors who send fixes.

## Maintainers

| Maintainer             | GitHub                                                       |
| ---------------------- | ------------------------------------------------------------ |
| leosycthe              | [github.com/leosycthe](https://github.com/leosycthe)         |
| naomii / kakonoomoidee | [github.com/kakonoomoidee](https://github.com/kakonoomoidee) |

## Reporters {#testers-and-bug-hunters}

A report is credited here only after its fix has been released, and a security report also only with the reporter's consent.

| Name       | GitHub                                       | Type |
| ---------- | -------------------------------------------- | ---- |
| Latfiansya | [@Latfiansya](https://github.com/Latfiansya) | Bug  |

<!--
Adding someone to Reporters:
1. Credit a report only after its fix has been released. Never list a report
   that is still open, or fixed but not yet in a release.
2. Credit a security report only with the reporter's consent. Ask first. If
   they want no credit, add no row.
3. Add one row per person, not per report. Keep the table in alphabetical
   order by GitHub handle, ignoring case.
   - Name: their GitHub handle, unless they ask for another name.
   - GitHub: @handle, linked to their profile.
   - Type: Bug or Security, nothing else.
4. Never put exploit details on this page. The finding, product and release
   belong in the issue, the advisory and the changelog, not here.
5. When the fix ships, add a "Thanks @handle (#number)" line to the matching
   changelog entry.
-->

## Contributors

A contribution is credited here once it has been accepted (merged).

| Name            | GitHub                                             |
| --------------- | -------------------------------------------------- |
| Abhishek Deepak | [@abhicodes-007](https://github.com/abhicodes-007) |

<!--
Adding someone to Contributors:
1. Credit a contribution once its pull request has been merged. Never list a
   pull request that is still open or was closed without merging.
2. Add one row per person, not per contribution. Keep the table in
   alphabetical order by GitHub handle, ignoring case.
   - Name: their GitHub handle, unless they ask for another name.
   - GitHub: @handle, linked to their profile.
3. Never put exploit details on this page. What changed belongs in the pull
   request and the changelog, not here.
4. When the change ships, add a "Thanks @handle (#number)" line to the
   matching changelog entry.
-->

The details of each report and contribution are published separately: in the issues and pull requests, each repository's Contributors page, the release notes and the changelog pages for the [CLI](/docs/cli/changelog) and the [desktop app](/docs/app/changelog).

## How to Report

### Bugs

Report a bug as an issue on the repository of the product it affects:

| Product                           | Where to report                                                                                 |
| --------------------------------- | ----------------------------------------------------------------------------------------------- |
| CLI                               | [Cointmu-ORG/CointMU-CLI issues](https://github.com/Cointmu-ORG/CointMU-CLI/issues)             |
| Desktop app and browser extension | [Cointmu-ORG/CointMU-App issues](https://github.com/Cointmu-ORG/CointMU-App/issues)             |
| Muvo mobile wallet                | [Cointmu-ORG/CointMU-MobileApp issues](https://github.com/Cointmu-ORG/CointMU-MobileApp/issues) |
| This docs site                    | [Cointmu-ORG/CointMU-Docs issues](https://github.com/Cointmu-ORG/CointMU-Docs/issues)           |

### Security Issues

::: warning
Do not post security findings in public issues, pull requests or discussions. Anyone can read them, including people who could use the finding against other users.
:::

Report a security issue privately through GitHub's private vulnerability reporting, on the repository of the product it affects:

1. Open the repository on GitHub: [CointMU-CLI](https://github.com/Cointmu-ORG/CointMU-CLI), [CointMU-App](https://github.com/Cointmu-ORG/CointMU-App), [CointMU-MobileApp](https://github.com/Cointmu-ORG/CointMU-MobileApp) or [CointMU-Docs](https://github.com/Cointmu-ORG/CointMU-Docs).
2. Go to the **Security** tab and select **Report a vulnerability**.
3. Fill in the form and submit it. Only you and the maintainers can see the report.

We aim to acknowledge reports within 72 hours and to provide a remediation timeline after triage. We will coordinate a disclosure date with you once a fix is available.

### What a Good Report Contains

- **Product and version**: which product, and which version (for the CLI, the output of [`cmu version`](/docs/cli/version)). For the docs site, the page URL.
- **Steps to reproduce**: the exact commands or clicks, from a fresh setup if you can.
- **Actual and expected behavior**: what happened, and what you expected to happen. Copy error messages as text.
- **Impact**: who is affected and what could go wrong, for example exposed keys, lost funds or a wrong balance.

Never put a real seed phrase, private key or password in a report.

## Scope and Rules

### In Scope

- The [CointMU CLI](/docs/cli/overview)
- The [desktop app](/docs/app/overview)
- The [browser extension](/docs/app/extension)
- The [Muvo mobile wallet](/docs/app/muvo)
- This docs site

### Out of Scope

- The campus nodes and servers
- Other people's accounts or wallets
- Denial of service
- Social engineering

### Testing Rules

Right now the CointMU network is reachable only from the campus network or through the VPN. Even with that access, test only with your own accounts and on an isolated local chain, such as the DevNet that [`cmu test`](/docs/cli/test) starts. Never test on the shared campus network.

### Credit, Not Rewards

There is no reward for a report. A finding earns credit on this page, under the rule in [Testers and Bug Hunters](#testers-and-bug-hunters).
