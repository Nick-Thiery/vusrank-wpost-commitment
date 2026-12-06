# VUSRank: public hash commitment for the W_post pre-registration

This repository holds SHA-256 digests only. It is a dated, public commitment to
the specification of the forward-window (W_post) evaluation of VUSRank, made
before the December 2026 ClinVar archive was read by the project.

VUSRank is a research prototype that prioritises hereditary-cancer variants of
uncertain significance for possible manual re-review. It does not classify
variants.

## What is committed

`SHA256SUMS.txt` gives the SHA-256 of three files in the project repository
(currently private), as they stand at commit
`8f64f3a15b1592c767e2a3ad34b9ca4d566e79b6` (6 December 2026):

| File | What it is |
|---|---|
| `PREREGISTRATION_round2.md` | The round-2 pre-registration, with its dated deviations log |
| `validation/round2_freezeA/manifest.json` | The Freeze A manifest: digests of the frozen lists, prompt, evidence stripper, score function and evaluator |
| `FREEZE.json` | The freeze record |

The freeze itself is the annotated git tag `round2/freeze-a` (commit `111316b`),
written 13 September 2026.

## What this does and does not establish

It establishes that files with these digests existed no later than the date this
repository was created and archived. The backward window (W_pre) ran on
13 September 2026 and its results are known; this commitment dates the
specification for W_post only.

No variant identifier, result or specification text is published here. When the
project repository is released, anyone can check the three files against these
digests:

    sha256sum -c SHA256SUMS.txt

Run from the root of the project repository checked out at the commit above.
The pre-registration's deviations log continues after this date, so later
versions of that file will not match; the commit above is the one committed to.
