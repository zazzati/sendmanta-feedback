# SendManta Feedback

Public tracker for SendManta bug reports and improvement ideas.

- Service: https://sendmanta.com
- Beta: https://beta.sendmanta.com
- This repository does not contain SendManta source code and does not handle
  account or payment support.

## What you can report

- A malfunction on the website, upload, download, shared links, portals, admin
  console, or email delivery.
- An improvement, new feature, or idea that would make the service more useful.
- A usability, accessibility, or clarity problem.
- An incorrect, missing, or unclear translation.

Use the forms available in **New issue**. Blank issues are disabled so reports
include the information needed for review.

## What not to post

Never publish:

- personal data of senders or recipients;
- contents of transferred files;
- active transfer links, passwords, or access codes;
- tokens, API keys, secrets, or logs containing credentials;
- screenshots showing unredacted personal data.

For security vulnerabilities use the private channel described in
[SECURITY.md](SECURITY.md). Do not open a public issue for a security problem.

## How triage works

1. A report enters the `status: triage` queue.
2. A maintainer, possibly assisted by an AI agent, reviews it.
3. If information is missing, it receives `status: needs-info`.
4. If it is useful and feasible, it receives `status: accepted` and a
   `priority: p0`-`p3` label.
5. If it is a duplicate, already covered, or not actionable, it receives the
   corresponding status.
6. Accepted changes may be tested on https://beta.sendmanta.com before any
   release to https://sendmanta.com.

The AI agent may prepare a summary, duplicate candidates, reproducibility,
impact, risk, cost, and feasibility notes. It does not close reports on its own
and does not publish to the private repository without human review.

## Main labels

- `bug`, `improvement`, `ux`, `translation`
- `status: triage`, `status: needs-info`, `status: accepted`,
  `status: duplicate`, `status: declined`, `status: beta`, `status: resolved`
- `priority: p0` (blocking and severe), `p1` (high), `p2` (medium),
  `p3` (low)

## Privacy

Only post what you are comfortable making public. This repository is public.
For reports containing personal data or confidential information, use the
official channels listed on the SendManta website instead of a public issue.
