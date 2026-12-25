---
id: "023-statecraft-profile-49"
title: "Adopt Statecraft profile 49"
status: approved
implementation: complete
created: "2026-12-25"
summary: >
  Moves the setup profile from github-actions-rust revision 29 to 49 through
  the plan-bound render. The judging jobs take their tools from the base
  commit or a verified release, and the owner's reserved acts carry their
  signature. The pin does not move, and no policy path changes.
amends:
  - "022-statecraft-profile-29"
amends_verification:
  - "022-statecraft-profile-29"
depends_on:
  - "022-statecraft-profile-29"
obligations:
  - id: "R-1"
    kind: requirement
    text: "The setup profile is github-actions-rust revision 49, applied only through Statecraft's plan-bound apply; no managed file is edited by hand."
    anchor: "3-behavior"
  - id: "R-2"
    kind: requirement
    text: "Every check spec 022 keeps required stays required, and the engine pin stays spec-spine 0.32.0."
    anchor: "3-behavior"
  - id: "R-3"
    kind: requirement
    text: "The recorded policy names the owner's signing key, so a reserved act needs the owner's signature over the pull request's head beside the environment approval."
    anchor: "3-behavior"
  - id: "V-1"
    kind: verification
    text: "Profile, pin, owner key and boundary checks below pass, with the gate."
    anchor: "verification"
    inputs:
      - "specs/023-statecraft-profile-49/spec.md"
---

# 023: Adopt Statecraft profile 49

## 1. Purpose

The released statecraft-cli 0.3.0 registers `github-actions-rust` revision 49
(Statecraft spec 191). Under it the judging jobs take their tools and the
tools' configuration from the base commit or from a verified release, install
the pinned spec-spine from its attested release without a cache, and give
their verdicts before anything of the change runs. A waiver that covers more
than dependency manifests and lock files asks for the owner.

## 2. Territory

This spec establishes no file. It amends spec 022 only by replacing its
revision-specific verification. Statecraft keeps ownership of every managed
file the plan renders. The compiler's output for this spec under
`.statecraft/derived/` is generated, and `make gate` refuses a tree whose
registry or index is stale.

## 3. Behavior

1. Revision 49 replaces revision 29 through `env upgrade` and the matching
   plan-bound apply, plan
   `setup-upgrade:94ad0fd2fae92030bdf36410f44de8ec285cc8080c6abc6a5482bf96010e8d4a`.
   It changes no policy path. Revisions 30 to 48 arrive with it.
2. `governance.owner_signers` is recorded, which every revision since 37
   requires. No other recorded setup parameter changes, and the pin stays
   `=0.32.0`.

## 4. Out of scope

Remote settings, release and publication.

## Verification

```verify:cli
scripts/check-authored-content.sh --self-test
python3 -c 'import json; p = json.load(open(".statecraft/setup/github-actions-rust.json")); assert p["revision"] == 49; assert p["parameters"]["require_ratified"] is True; assert len(p["parameters"]["ownerSigners"]) == 1; assert {"job": "wire-witness-boundaries", "workflow": ".github/workflows/wire-witness-boundaries.yml"} in p["parameters"]["extra_required_jobs"]'
.bin/spec-spine --version | grep -qx 'spec-spine 0.32.0'
python3 -c 'import json; p = json.load(open(".statecraft/environment.json"))["pins"]; assert p["spec_spine"] == p["producer"]["version"] == "0.32.0"'
grep -q 'new crate (ignored)' scripts/statecraft/guard-policy-files.sh
make gate
```
