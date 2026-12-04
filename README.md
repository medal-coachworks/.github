# .github

This repository holds the public profile for the Medal Coachworks organization and the
default "community" files that GitHub applies to every repository in the organization.

## How GitHub uses this repository

A repository named `.github` is special. GitHub reads it in two ways:

1. **Organization profile.** `profile/README.md` is shown on the organization's home page.
2. **Default files.** When a repository in the organization has no file of its own, GitHub
   falls back to the one here. That covers the security policy, the contributing guide,
   the pull request template and the issue forms.

A repository can override any default by adding its own copy. One catch: if a repository
has *any* file in its own `.github/ISSUE_TEMPLATE/` folder, none of the issue forms here
apply to it.

## What is here, and why

| File | What it does | Why it exists |
| --- | --- | --- |
| `profile/README.md` | The public organization page | People arrive here from an invitation and need to know who we are. |
| `SECURITY.md` | How to report a security problem | Without it, a problem tends to be reported in a public issue, where anyone can read it. |
| `CONTRIBUTING.md` | How a change goes from idea to live | One short page everyone can be pointed to, instead of explaining the flow each time. |
| `PULL_REQUEST_TEMPLATE.md` | Pre-fills every new pull request | Prompts the author to say what changed and how they tested it, which makes review faster. |
| `ISSUE_TEMPLATE/config.yml` | Turns off blank issues | Every issue then starts from a form, so none arrives without the details needed to act on it. |
| `ISSUE_TEMPLATE/bug_report.yml` | Form for reporting a problem | Forms collect structured answers that a reviewer or an AI agent can act on directly. |
| `ISSUE_TEMPLATE/feature_request.yml` | Form for asking for something new | Asks for the problem and what "done" looks like, not only the idea. |
| `CODEOWNERS` | Requires review from Medal's reviewers | A change here reaches every repository in the organization, so it must be reviewed. |

`CODEOWNERS` is the one file that is **not** a default: GitHub never inherits it. It only
protects this repository. Each other repository carries its own.

## Rules for this repository

- **It is public.** Never add client names, internal details or anything you would not
  put on a website.
- **Changes go through a pull request** reviewed by a second member of Medal staff.
- **Write for small-business owners.** Most readers of these files are not engineers.

---

All rights reserved, Medal Marketing.
