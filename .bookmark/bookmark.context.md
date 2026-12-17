BOOKMARK_IDENTITY: scope=repo; project=orca; repo_path=/Users/tal/Desktop/project/orca; branch=main; head=21d1c5542e7e2262710a589c0ef8460e4199b2ee; written=2026-12-17T06:47:55Z

## Current task
Make `git fetch` / `git pull` for this repo use a local HTTP proxy. Remote is `https://github.com/stablyai/orca.git`.

## Status
Completed: confirmed the proxy is already configured and that GitHub access through it works. No repository files were changed for this task.
Validated:
- `/Users/tal/.gitconfig` has `[http "https://github.com"] proxy = http://127.0.0.1:7890`.
- ApexCore is listening on TCP `*:7890`.
- `curl --proxy http://127.0.0.1:7890 https://github.com/` returned HTTP 200 in about 3.0s.
- With proxy environment variables unset, `GIT_TRACE=1 git ls-remote origin HEAD` connected to `127.0.0.1:7890`, tunnel `HTTP/1.1 200`, then `HTTP/2 200` for `https://github.com/stablyai/orca.git/info/refs`.
Not committed. Not pushed. Not deployed. Working tree was clean except untracked `/Users/tal/Desktop/project/orca/.bookmark/`.

## Remaining work
None for the proxy request. Local `/Users/tal/Desktop/project/orca/.git/config` has no `http.proxy` entry; the global GitHub rule already applies.

## Decisions
Leave git config unchanged. Do not add a duplicate local `http.proxy`. The existing global rule is the setting that makes pulls for this repo use `http://127.0.0.1:7890`.

## Risks and open questions
Unknown whether the user wanted a proxy other than `127.0.0.1:7890`; they did not name another address. Unknown whether a shell that still exports `http_proxy` / `https_proxy` / `ALL_PROXY` (this agent session saw Cursor sandbox `127.0.0.1:58714`) changes which proxy Git uses; the successful trace was run with those variables unset.

## Sources of truth
- `/Users/tal/.gitconfig`
- `/Users/tal/Desktop/project/orca/.git/config` (`remote.origin.url`, branch `main`)
- This file: `/Users/tal/Desktop/project/orca/.bookmark/bookmark.context.md`

## Next steps
If the user names a different proxy, set only that value in `/Users/tal/.gitconfig` under `[http "https://github.com"]`, or add the same key to `/Users/tal/Desktop/project/orca/.git/config` if they want it repo-local. Re-check with proxy env vars unset: `git -C /Users/tal/Desktop/project/orca ls-remote origin HEAD` and confirm the trace shows the intended `127.0.0.1` port.
