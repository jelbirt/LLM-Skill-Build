# <project> ledger

- Repo: `<path>` (<GitHub owner/name>)
- Plan docs: `<path or none>`
- Manager session: not started
- Ask session: not started
- Last checked against git and GitHub: <date>

## Right now

Rewritten at the end of any Manager turn where it changed, so a new Manager session can pick
up from here with no handoff prompt. At most ten lines.

- Manager: one session writes this ledger at a time (see the header).
- In the middle of: <what the user and the Manager were working through, and the last
  question or step>
- Running: <workers and what each is doing; background runs, local servers, browser tabs,
  each with how to check it (session id, PID, port)>
- Next: <what the Manager was about to do>
- Updated: <date and time>

## Open asks

The user's requests, word for word, in the order they made them. An ask closes only with a pointer
to where it was answered (a message date, a PR, a commit). Closed asks move to the bottom
of this table and are deleted once a week.

| # | Date | The user's words | Status | Answered where |
|---|---|---|---|---|

## Waiting on the user

Numbered one-line questions. Each says what is blocked until they answer.

1.

## Workstreams

| Name | Session | Branch | PR | Status | Next step |
|---|---|---|---|---|---|

## How it works now

The product as it is today, one fact per line, each ending with its source: (the user,
<date>), (checked in code or live, <date>), (merged in PR n), (the user asked, <date>, not
re-checked) or (from notes, <date>, not re-checked). Lines from the user, a check or a
merged PR win over plan docs and memory where they disagree. See the skill's "How it
works now".

- <fact> (<source>)

## Decisions

Dated, in the user's words where possible. Plan-level decisions that live in the plan docs are
linked, not copied.

- <date>: <decision> (<where it was made>)

## Names

Every term a session coins gets one plain line here. An entry does not excuse defining the
term for the user: the first time it comes up in a session, say what it is.

| Term | Plain meaning |
|---|---|

## Later

Things the user set aside, with when to pick each up. Items already in the plan docs are linked.

## PR log

Every PR, including bot PRs. Type is one of: actions-bump, dep-patch, dep-minor, dep-major,
docs-only, tests-only, config, code. Outcome is one of: merged as-is, merged after changes,
closed. "After changes" means the merged head differs from the head SHA in the Note, which
the Manager records when it sends the packet.

| PR | Opened | Type | Author | Outcome | Review rounds | Note |
|---|---|---|---|---|---|---|

## Review rounds

Open PRs only; a PR's rows are deleted when it merges or closes (git history keeps them).
One row per finding, so the integration reviewer can spot a problem coming back.

| PR | Round | Head | Tier | Finding (file:line, one line) | Fixed in |
|---|---|---|---|---|---|
