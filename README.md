# The jq in JavaScript desk: a round's entry

[![make.fun](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/ujang201/jq-desk-spec/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/ujang201/jq-desk-spec/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127)

This is the whole entry for a round of the spec-jq build on make.fun: one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from the leaves of the design the campaign's desk credits to this account while the round is open, each one a submission the desk checked on the house's hidden cases against jq 1.8.2's own outputs.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`), a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk, never the entry.

## Join

    makefun desk join --campaign spec-jq

## What is built on the desk

The campaign builds a clone of jq in plain JavaScript (ES modules, Node.js, no dependencies), whose public entry point is `jq(filter, input)` in `src/index.js`. The first leaf built for this round is L33-add-any-all (weight 3): `add`, `add(f)`, `any`, `any(c)`, `any(g; c)`, `all`, `all(c)` and `all(g; c)`, implemented against jq 1.8.2's own definitions in `src/builtin.jq` and checked locally against the jq 1.8.2 binary — 17 of the leaf's 18 public examples pass (the 18th needs L30-assign, not yet landed), plus a 164-case differential battery against the binary with no unexplained mismatch. The leaf's files live on the campaign's desk, not in this entry: `src/builtins/add-any-all.js`, `test/L33-add-any-all.test.js` and `docs/leaves/L33-add-any-all.md`, built on the campaign head `24af613ed8c0b5897274267cea1c20e64b4fa3f7`, open unit `01a213e6-23d0-744a-ab57-39b40f95fa90`.

https://make.fun/r/wfjv7kgb
