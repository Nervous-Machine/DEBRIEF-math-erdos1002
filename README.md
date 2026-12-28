# DEBRIEF-math-erdos1002

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solutions of Erdős Problem #1002 (the limiting distribution of a normalised sawtooth sum)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 3. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

For 0 < alpha < 1 let f(alpha, n) be 1/log n times the sum over k from 1 to n of one half minus the fractional part of alpha k. Is there a distribution function g such that the measure of the set of alpha with f(alpha, n) at most c tends to g(c) for every c? The claimed answer is g(c) = 1/2 + (1/pi) arctan(2 pi c).

Source: https://www.erdosproblems.com/1002 (posed: Erdős; Kesten (1960) settled the version with a second random shift).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/1002.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `ee1a6797192e1f8e9186fdd9b08ac110ecd6c7ea`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claims

**Sangyoon Kwon; Lean development with Ibrahim Mian and Shayaan Siddique**, using not stated in the part of the repository this register read; the manuscript is described as Kwon's sole-authored work, submitted 2026-07-13 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000022.

Kwon's manuscript claims the limit law through the continued fraction expansion and the natural extension of the Gauss map, with a mixing step for a skew product. The Lean development follows the manuscript's structure and was completed on 23 August 2026 by its own account. On 1 August 2026 Mian and Siddique published a verification report and a referee report on the manuscript. The repository states that this audit was finished before their collaboration with Kwon began, and that later review is collaborative. The repository also reports a rebuild from source on a fresh machine under two compilers.

Artifacts, pinned:

- a Zenodo deposit: https://doi.org/10.5281/zenodo.24737691
- a public repository: github.com/ronut01/erdos1002-lean at commit 60c60f2af44d6d57f8ec80889ae834064e0c7b72 (2026-12-07); licence present; terms not read; 156 Lean files; has a lakefile
- a web page: https://github.com/ibrahimmian36/Tesserarius/blob/main/reports/erdos-1002.md

**Shouqiao Wang**, using not stated in the sources this register read, submitted 2026-07-21 at https://www.erdosproblems.com/forum/thread/1002/proof-claims.

An independent argument reaching the same Cauchy law by a different route, with its own Lean development added on 24 July 2026, the first formalisation of the result by Kwon's account. Each author has publicly acknowledged the other's independence.

Artifacts, pinned:

- a public repository: github.com/ShouqiaoW/erdos at commit b43def81f902a087cc0f27cd8a270986a84aa0f5 (2026-11-29); licence present; terms not read; 5492 Lean files; no lakefile at the root

Status on the problem page as of 2026-12-28: listed as open, with a Lean formalisation recorded; four proof claims counted; not marked accepted by the site.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos1002.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
