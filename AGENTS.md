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

Testing happens on a separate dev instance, never on production.
`AGENTS.local.md`, which is gitignored, describes the instance this project
uses. If it is missing, ask the user for it before you touch the dev instance.
`docs/development.md` says how to use the instance and its scripts.

## Commits and branches

`main` is reviewed code and accepts changes only through a pull request.
Every change happens on its own feature branch, cut from `main`.

When the user says to commit, do all of this:

1. Commit on the feature branch. Keep commits small and messages plain.
2. Push the feature branch.
3. If the change needs a test on the dev instance, deploy the branch to the
   dev host with the command in `AGENTS.local.md`. A change to docs or scripts
   alone does not need a deploy.

Code reaches the dev host only through git. Do not `rsync` or `scp` files to
it.

Keep instance-specific values (hostnames, emails, network names) out of
tracked files. This is a public project. Examples use example.com.

Pull requests are squash-merged, and the title becomes the commit message.
Keep the title short, and assume that it is shown next to a link to the pull
request.
