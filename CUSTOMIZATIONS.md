# pstack customizations

This file lists the personal changes made on top of the agents build of pstack. It exists only on the `main` branch.

- `upstream` holds the exact build output from agent-plugin-factory. Never edit it by hand.
- `main` is `upstream` plus the changes listed here. Install this branch.
- `git diff refs/heads/upstream main --` shows the full set of changes.
- Upstream comes in by merge (`python3 -m factory sync pstack`). Never rebase or rewrite `main`: the shared installer pins audited releases.

Each change has one entry. Its commits start with its ID, for example `C-001: …`. When resolving a merge conflict, re-apply the **Intent** instead of keeping the old wording. Status is `active` or `retired`. Retire an entry when upstream covers it or you no longer want it, and keep it as history.

## Principles

A clean merge only means no customization collided with upstream. New or reworded upstream text can still break these rules. Every file on `main` must follow them, including files upstream adds later. Each active entry's Intent is one of them: `Touches:` lists the files the entry edited, but the Intent applies to every file.

- **P-1** Arena defaults to two runners. Eval and no-prose use one trial per condition. Apply the economy policy before delegation and obtain approval for wider runs.
- **P-2** Codex and Pi share the full Cursor catalog. Keep supporting text in docs and preserve explicit invocation for opt-in workflows, with working links and a host-specific adapter for dispatch and evidence.
- **P-3** Statechart runs only on trusted inputs. Keep its tools and fixtures faithful to upstream and preserve the executable launcher.


`python3 -m factory audit pstack` writes `audits/<upstream sha12>.md`, with one row for every path the new upstream build changed. Read each change against these principles, then give every row a verdict:
- `complies`;
- `n/a`;
- `port`, when it was fixed in the port hook or overlay;
- the `C-NNN` it was fixed under.

`python3 -m factory push pstack` refuses a new upstream build until that audit is committed and complete.

Entry format:

```
## C-NNN — <area>: <short title>  [active]
Intent: what must be true afterwards, written so it survives upstream rewording.
Why: the reason for the change.
Touches: path/to/file, path/to/folder/
Check: how to confirm it still holds.
```

<!-- entries below, newest last -->
