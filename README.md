# dasd — hunt worker repo

Second-account compute for the coding-theory records hunt (beats vs the
Craftly claim set). Same engines as `MD-Mushfiqur123/discoveries-lab`:

- `a3-hunt` — 20 parallel tabu jobs hunting A3(n,d,w) witnesses (default:
  A3(9,4,8) target 59, seeded with our verified 58-tie)
- `d2-hunt` — 20 parallel bitset-tabu jobs hunting a 17-word binary
  insertion-deletion code, ID-distance 7 (Craftly claim: 16)

Run from the Actions tab (workflow_dispatch). Witnesses are verified
in-job and committed to the `a3-hunt-findings` branch. 24/7 via
self-chaining.
