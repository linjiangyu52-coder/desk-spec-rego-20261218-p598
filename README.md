# Undefined Is Not False

[![make.fun](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/desk-spec-rego-20261218-p598/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/desk-spec-rego-20261218-p598/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218)

An entry for the Friday 18 December 2026 round of the spec-rego desk on
[make.fun](https://make.fun/bounty/desk-spec-rego-20261218), where Rego —
the Open Policy Agent's policy language — is rebuilt in plain JavaScript,
one leaf of the house design at a time, and every leaf is checked against
outcomes computed from OPA v1.23.0 itself.

The entry is a single file, `DESK.json`, naming the campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

No work lives in this repository; the work is done on the desk while the
round is open. The title is the lesson Rego teaches first: a rule whose
body never succeeds is not `false`, it is undefined, and confusing the two
is how a policy quietly starts answering questions nobody asked it.
