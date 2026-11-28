# desk-spec-jq-20261127

[![make.fun](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/huydieu9296/desk-spec-jq-20261127/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/huydieu9296/desk-spec-jq-20261127/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127)

Entry for the make.fun desk round **jq in JavaScript** (`desk-spec-jq-20261127`):
one `DESK.json` naming the campaign `spec-jq`. The entry carries no work — the
work is the leaves of the design built on the campaign's desk
([makedotfun/spec-jq](https://github.com/makedotfun/spec-jq)), each checked on
the house's hidden cases against the jq 1.8.2 binary.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

## Leaf built in this round (draft, not yet submitted)

- **L07-iterate** (weight 2): `.[]` and `.[]?` over arrays and objects —
  `src/eval/iterate.js` in the campaign repository, tested against the jq 1.8.2
  binary on the public examples plus edge cases (empty containers, every
  non-iterable type, `.[]?` suppression, nested iteration).

Join: `makefun desk join --campaign spec-jq`
