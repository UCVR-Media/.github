# UCVR-Media organization defaults

Default community health files for all repositories of the UCVR-Media
organization. A repository that has its own `.github/ISSUE_TEMPLATE` folder
uses its own templates instead.

This repository is public because GitHub applies organization-wide issue
templates only from a public `.github` repository. It must never contain
secrets, customer names or customer data.

## Issue templates

`.github/ISSUE_TEMPLATE/` holds three issue forms:

| Template | Label | Use |
| --- | --- | --- |
| Bug | `bug` | something does not work |
| Request | `request` | a change or feature asked for |
| Update | `update` | Shopware, extension, theme or server updates |

Each form asks for the customer or shop and the time spent. Further time is
added as a comment in the form `Time: 1.25h`, so it can be summed up per
customer later.

A template's label is only set if the label exists in the target
repository. `bug` is a GitHub default; `request` and `update` have to be
created in every repository (and in this one). New repositories: create
both labels when the repository is set up.
