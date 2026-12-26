---
id: "024-statecraft-profile-51"
title: "Adopt Statecraft profile 51 and spec-spine 0.33"
status: approved
implementation: complete
created: "2026-12-26"
summary: >
  Moves the exact engine pin from 0.32.0 to 0.33.0 and the setup profile from
  github-actions-rust revision 49 to 51, in two pull requests: first the pin,
  with this spec; then the plan-bound profile render, which changes no policy
  path. The owner's signature may then name the content of a change.
amends:
  - "023-statecraft-profile-49"
amends_verification:
  - "023-statecraft-profile-49"
refines:
  - aspect: "exact-governance-engine-pin"
    unit: "spec-spine.toml"
depends_on:
  - "019-statecraft-profile-28"
  - "023-statecraft-profile-49"
obligations:
  - id: "R-1"
    kind: requirement
    text: "The setup profile is github-actions-rust revision 51, applied only through Statecraft's plan-bound apply; no managed file is edited by hand."
    anchor: "3-behavior"
  - id: "R-2"
    kind: requirement
    text: "The engine pin, the installed engine and the recorded producer all agree at spec-spine 0.33.0."
    anchor: "3-behavior"
  - id: "R-3"
    kind: requirement
    text: "Every check spec 023 keeps required stays required, and the recorded policy still names the owner's signing key."
    anchor: "3-behavior"
  - id: "V-1"
    kind: verification
    text: "Profile, pin, owner key and boundary checks below pass, with the gate."
    anchor: "verification"
    inputs:
      - "specs/024-statecraft-profile-51/spec.md"
---

# 024: Adopt Statecraft profile 51 and spec-spine 0.33

## 1. Purpose

The released statecraft-cli 0.4.0 registers `github-actions-rust` revision 51
and links spec-spine-core 0.33.0. Since revision 50 (Statecraft spec 169) the
gate also admits an owner's signature over the content of a change, so a
rebase that keeps the change keeps the signature; the signature over one head
stays valid. Revision 51 (Statecraft spec 196) adds an optional setting for
version bumps, which this repository does not declare.

## 2. Territory

This spec establishes no file. It refines the exact engine pin in
`spec-spine.toml` and amends spec 023 only by replacing the revision and pin it
binds and its verification. Statecraft keeps ownership of every managed file
the plan renders. The compiler's output for this spec under
`.statecraft/derived/` is generated.

## 3. Behavior

1. The pin moves first. `env upgrade` withholds the profile while the pin
   differs from the producer it links, and the policy-isolation guard refuses
   `spec-spine.toml` beside any path other than its owning spec and the
   generated records. So the first pull request holds the pin, this spec and
   the regenerated records.
2. The second pull request replaces revision 49 with 51 through `env upgrade`
   and the matching plan-bound apply. It changes no policy path.
3. No recorded setup parameter changes. `governance.approval_app`,
   `governance.cell_acts` and `review.bump_labels` stay undeclared, so no
   required check is added.

## 4. Out of scope

Remote settings, release and publication.

## 5. Implementation record

**2026-12-26.** The pin landed first. The released statecraft-cli 0.4.0 then
rendered revision 51, renderer identity
`832b33119b0193d584c5188042b8fa203e8303e9aee2353ce95b60fe66b5b723`, plan
`setup-upgrade:64f71b1847541c2b81c90b788a229cb4e2b9371d505049f9dc589987a51418be`.

## Verification

```verify:cli
scripts/check-authored-content.sh --self-test
python3 -c 'import json; p = json.load(open(".statecraft/setup/github-actions-rust.json")); assert p["revision"] == 51; assert p["parameters"]["require_ratified"] is True; assert len(p["parameters"]["ownerSigners"]) == 1; assert {"job": "wire-witness-boundaries", "workflow": ".github/workflows/wire-witness-boundaries.yml"} in p["parameters"]["extra_required_jobs"]'
test "$(.bin/spec-spine --version)" = "spec-spine $(sed -n 's/^required_version = "=\(.*\)"$/\1/p' spec-spine.toml)"
python3 -c 'import json; p = json.load(open(".statecraft/environment.json"))["pins"]; pin = [l.split("=")[-1].strip(chr(34) + chr(10)) for l in open("spec-spine.toml") if l.startswith("required_version")]; assert [p["spec_spine"]] == [p["producer"]["version"]] == pin'
grep -q 'new crate (ignored)' scripts/statecraft/guard-policy-files.sh
make gate
```
