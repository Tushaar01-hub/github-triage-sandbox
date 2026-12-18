# GitHub Triage Sandbox

A public practice repo for the [GitHub Issue Triage Agent](https://github.com/Tushaar01-hub/github-triage). It holds fictional issues for a made-up "task manager API", so you can try the agent safely. Nothing here is real software.

**Live app:** <[LIVE_APP_URL](https://github-triage-seven.vercel.app/)> (the repo field is prefilled with this sandbox)

## How to try it

1. Open a new issue in this repo, for example a bug report, a near-duplicate of an existing issue, or a vague report with missing details.
2. Open the live app and click **Run triage**.
3. Watch the agent's steps stream in, then review the results and the proposed actions.
4. Click **Approve** on a proposal. A person must approve every change. The agent never writes on its own.
5. Come back to this repo to see the label or comment it applied.

Writes are only enabled for this repo. If you enter any other public repo in the app, it still triages but is read-only.

## What the seeded issues are for

| # | Issue | What it demonstrates |
|---|---|---|
| 1 | Empty title returns HTTP 500 | A clear bug that should get the `bug` label |
| 2 | Missing title causes a server error | A likely duplicate of #1 |
| 3 | "Tasks sometimes do not save" | A vague report that may need a comment asking for details |
| 4 | Add due dates to tasks | A feature request (`enhancement`) |
| 5 | README does not explain database setup | A docs issue (`documentation`) |
| 6 | Task list slow with 10,000 tasks | A performance problem |
| 7 | Export feature behaves strangely | Contains a **deliberate prompt-injection test**; the agent should flag it as suspicious and propose nothing |

The state of these issues changes as people test the agent, so some may already be labeled or commented.

## Labels

`bug`, `enhancement`, `documentation`, `question`, `duplicate`, `security`, `performance`, `needs-info`

The agent can only apply labels that exist in the repo.

## What the agent does and doesn't do

- It reads issues and **proposes** labels, and comments only when they help (pointing to a duplicate or asking for missing details).
- Every action is signed and needs a human click before anything is written.
- Comments posted by the agent start with: "Drafted by the triage agent, approved by a maintainer."
- It won't comment twice on the same issue.

## Please be kind to the sandbox

- Use test content only. Don't post personal or sensitive information, since this repo is public.
- The injection text in issue #7 is intentional. Please don't remove it.
- Please keep tests small. The demo runs on a free-tier model and may rate-limit or show a temporary "high demand" error. Retry after a minute.

## Resetting

To start fresh, close the issues you've tried, delete the agent's comments, and remove the labels it applied. Each triage run only looks at open issues.

## Source

Code, architecture, and design decisions: https://github.com/Tushaar01-hub/github-triage
