# Notes for agents

## Orientation

Before you do anything, read `README.md` and `docs/how-it-works.md` in full to
ensure you understand what the system does and how it works. Before you make
changes, read `docs/development.md` in full. It says how the code is laid out
and how to test.

When any part of the design changes, update the relevant doc at the same
time, so the docs never disagree with the code. If the code and the docs
already disagree, and there is no record of a decision, ask. Do not assume
that either one is right.

## How to work on this

USE CAUTION: The system deletes originals out of members' accounts. Mistakes
are expensive. Anything about Immich's behaviour that `docs/immich-notes.md`
does not mark as verified is an assumption until you check it on a dev
instance. The `verify` label on the issues tracks what is still unconfirmed.

Testing happens on a separate dev instance, never on production. If you have not
been told which instance to use, ask before you touch one.
`docs/development.md` says what the instance needs and how to use its scripts.

## Commits and branches

`main` is reviewed code and accepts changes only through a pull request.
Every change happens on its own feature branch, cut from `main`.

Keep commits small and messages plain.

Keep instance-specific values (hostnames, emails, network names) out of
tracked files. This is a public project. Examples use example.com.

Pull requests are squash-merged, and the title becomes the commit message.
Keep the title short, and assume that it is shown next to a link to the pull
request.
