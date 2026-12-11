# How this page is built

`README.md` is generated. Edit `README.template.md`; the section between its
`BEGIN GENERATED` and `END GENERATED` markers is written by
`render_readme.py` and overwritten on every refresh.

| Command | What it does |
| --- | --- |
| `python3 tools/render_readme.py` | prints the page it would write |
| `python3 tools/render_readme.py --write` | rewrites `README.md` |
| `python3 -m unittest discover -s tools -t tools` | runs the tests |
| `tools/verify_public_only.sh` | proves the page carries no private work |

`.github/workflows/refresh-activity.yml` runs the renderer daily, and commits
`README.md` only when the public record has moved.

## Three decisions worth knowing

**The renderer never authenticates.** It reads no token from the environment
and builds no `Authorization` header, so its output cannot grow when it is
handed more access. This is what keeps private repository names and private
pull requests off a public page — not a filter, which would have to list the
private names in this repository to work.

The cost is GitHub's unauthenticated rate limit of 60 requests an hour per
address. A refresh spends about 15. A run that gets throttled retries, then
fails; the page keeps its last numbers.

**Nothing free-form from the record reaches the page.** Everything rendered is
a repository name, an integer, a date, or a URL built from those. Pull request
titles, commit messages and branch names are read and never printed, so a title
mentioning a private project cannot publish it.

A repository name reaches the page only if an unauthenticated listing or an
unauthenticated search returned it this run, neither of which can return a
private repository. The event feed is a third source and is not trusted on its
own: an event naming anything outside that proven set is dropped, counted to
the log, and never named there — the log of a public repository is public too.

That is also why the table names repositories without describing them: a
repository's own public description is free text, and one of ours names two
repositories that are not public.

**A failure leaves the page stale rather than wrong.** Any failed read aborts
before a byte is written, so `README.md` keeps its last good content — with the
timestamp it was counted at, on the page, where a reader can see it is old. The
workflow then opens an issue here, and the badge on the page turns red.

The remaining gap: GitHub disables scheduled workflows in repositories that go
60 days without activity, and a disabled schedule fails nothing. The visible
timestamp is what covers that case.

## Why something outside the workflow also refreshes this page

The workflow's biggest weakness is not its logic but its address. It runs
unauthenticated — deliberately, and that must not change — against a rate limit
of 60 requests an hour *per IP*, and a hosted runner's IP is shared with every
other job on the same machine. A run spends about 15 requests and still fails
with `403 rate limit exceeded`, sometimes twice in a week, and the page then
carries numbers older than its own promise.

So the same renderer also runs once a day on a machine with its own address,
which spends the same 15 requests and is not competing with anyone. It pulls,
renders, and pushes only when the file changed. Two writers, one renderer, no
shared code path that behaves differently.

That outside job is `profile_readme_refresh.sh`; the repository is unaware of it
except as commits. If it ever needs to be replaced, the requirement is only that
the machine has an address of its own and runs the renderer unauthenticated.

