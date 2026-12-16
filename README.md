# CAIN-42 · RSI-RESID-3 — adaptive meta-evolution, adversarial residual soundness

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

**External verification of this repository: open · Model calls: 0 · Confirmatory verdict: `H1_FAIL_H2_PASS_BOUNDED`**

This package is the complete, offline-inspectable record of **RSI-RESID-3** (FIRME AI
CORPORATION), plus two follow-up development pilots (RESID-4, RESID-5) that are explicitly
**not** confirmatory.

The headline is a failure. CAIN-42 did **not** defeat the static-best-arm ceiling. It did
produce one bounded soundness improvement. Nothing here establishes AGI, Level E, or
third-order recursive self-improvement.

---

## 1. What was tested

RESID-3 narrowed the cycle to two decisive gaps left open by RSI-RESID-2:

| Hypothesis | Question | Verdict |
|---|---|---|
| **H1** | Does an in-step exact→noise fallback beat the static noise-robust arm? | **FAIL** |
| **H2** | Can a structural audit detect structured residual mismatches inside the calibrated ±8 bound? | **PASS (bounded)** |
| H3 multi-regime | — | NOT TESTED |
| H4 residual efficiency | — | NOT TESTED |
| H5 inverse-free typed recursion | — | NOT TESTED |
| H6 third-order causality | — | PARTIAL / INCONCLUSIVE |
| H7 cross-lineage transfer | — | PARTIAL (predecessor only) |
| H8 compute | — | PASS |
| H9 independent verification | — | PASS |
| H10 external replication | — | **FAIL (0)** |

---

## 2. H1 — the static-best-arm ceiling held

A 42-step, 8-phase stream, 16 seeds, identical task order per seed. `V3_INSTEP` tries an exact
solve, then falls back to the noise-robust solve, with a mode bit.

| controller | solve | ops/step | efficiency |
|---|---:|---:|---:|
| `STATIC_NOISE` | **0.8529** | **11,262** | **0.7628** |
| `STATIC_EXACT` | 0.6471 | 3,378 | 0.6200 |
| `V3_INSTEP` | **0.8529** | 12,846 | 0.7502 |

- Paired efficiency: `V3` wins **0**, loses **16**, ties **0**.
- Per-phase: the static arm is already cheap on clean phases (`P1` 489, `P6` 121, `P8` 728
  ops). `V3` adds cost on noisy/trap phases (`P3` 23,341→26,610; `P7` 20,632→24,512) without
  solving anything static misses.
- **Diagnosis:** the RESID-2 gap is a **solve-rate gap on Lineage B/trap tasks**, not an
  adaptation-lag or routing-cost problem.

Component-level falsification only; the stream has no compositional memory. It is not a
refutation of every possible adaptive meta-policy.

---

## 3. H2 — structural residual soundness (bounded pass)

Adversaries were constrained to the calibrated `±8` residual bound:

- zero-mean balanced parity: `±5 * (2*parity − 1)`;
- feature-dependent residual: `2 * len`.

| metric | value |
|---|---:|
| traps detected | **36/40 (90.0%)** |
| balanced-parity traps | 16/20 (80%) |
| feature-dependent traps | 20/20 (100%) |
| RESID-2 magnitude certificate | 20/40 (50%) |
| clean false rejections | 51/499 (10.2%) |
| detection Wilson 95% | [0.769, 0.960] |
| false-rejection Wilson 95% | [0.0786, 0.1319] |

The certificate accepts every zero-mean parity trap because the residual is within bound. The
audit rejects 16/20 using residual-regression t-statistics and matched-pair parity contrasts.
Four traps remain undetected. **This is a statistical detector, not a proof of semantic
correctness.**

---

## 4. Follow-up pilots (development only, registration refused)

### RESID-4 — depth-2 basis lifting

Products of two declared terms (1,478 terms, up to 4 factors). On the nine tasks the static
solver missed:

| family | misses | solved by P2 |
|---|---:|---:|
| BN7 | 3 | **3/3** |
| BN10 | 6 | **0/6** |

Partial mechanism. It does not close the ceiling.

### RESID-5 — multi-anchor depth-2 lifting

Trying every nonzero visible anchor instead of the first three:

| measurement | result |
|---|---:|
| static misses solved in isolation | **9/9** (BN7 3/3, BN10 6/6) |
| deployed controller gain | **+1 task of 42** (0.8529 → 0.8824) |
| ops/step | 15,662–16,940 vs static 14,040–15,307 |

The deployed controller gains only one task because the second failure is an **exact
visible-consistent program that is wrong on hidden data** — a false positive that prevents the
lift from firing. The bottleneck is **identifiability**, not search depth.

Both pilots are recorded as `registration: REFUSED`. They are **not** evidence of a static-
ceiling defeat.

---

## 5. Reproduce

### Sealed package (primary)

```bash
cd studies/RESID-3
python3 -I verify_resid3_offline.py            # zero-CAIN verifier, 0 errors expected
cd reproduce_resid3 && python3 -I reproduce_resid3.py   # standalone kit, exact numbers
```

The standalone kit reproduced the exact primary numbers in **22.34 s** on the reference host.

### Tamper tests

```bash
cd studies/RESID-3
python3 seal_resid3.py --tamper-selftest       # 4/4 tampering classes caught
```

### Integrity values

- Prereg payload SHA-256: `21fb6d3adf76d61403dc301c9f7b9aec9ea647c0aaa4164e2ee2dcbca28dd007`
- Merkle root (39 sealed files): `b70f8cfcbf250923e8cdc8e7bffa96323c4257f3f399a7c9ded5180c24fc00de`
- Internal Ed25519 signature verified locally.
- **RFC-3161 caveat:** the timestamp was obtained **after** the confirmatory run. The prereg
  file was written before the run, but the external clock does **not** prove ordering. This is
  disclosed, not hidden.

---

## 6. What this does not show

- No AGI, Level E, or third-order RSI claim.
- No external replication (count remains **0**).
- No claim that the static ceiling is defeated.
- H3–H5 were not re-run in this cycle.
- The H2 audit cost is an estimate (200 ops/candidate), not separately instrumented; the
  compute ledger says so.
- The H2 detector has a measured 10.2% false-rejection rate and four missed parity traps.

---

## 7. File map

```
studies/RESID-3/
  RESID3_RESEARCH_REPORT.md        full report, gate table, direct answers
  RESID3_PREREGISTRATION.json      frozen hypotheses, seeds, thresholds, stopping rules
  RESID3_RAW_RESULTS.json          every H1/H2 row
  RESID3_STATISTICS.json           aggregates, Wilson CIs, compute ledger
  RESID3_FAILURE_REGISTER.json     H1 falsification and open misses
  RESID3_SOUNDNESS_REPORT.json     H2 result and limitations
  RESID3_COMPUTE_LEDGER.json       charged ops, including failed search
  verify_resid3_offline.py         zero-CAIN verifier
  reproduce_resid3/                standalone reproduction kit
  MERKLE_MANIFEST.json(.sig)       sealed manifest + signature
pilots/RESID-4/                    depth-2 lifting pilot (REFUSED)
pilots/RESID-5/                    multi-anchor lifting pilot (REFUSED)
```

---

## 8. Canonical source

- Private research repo, branch `rsi-resid-3`:
  <https://github.com/cainstudio/Cain-42/tree/rsi-resid-3/CAIN42_RSI_RESID3_2026-12-13>
- Public evidence index: <https://github.com/cainstudio/cain-42-master-evidence>

**Status remains:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED.

## External verification of CAIN-42
[Amanda](https://github.com/cainstudio/cain-42-external-review-ledger) signed a paid offline review of 100 public repositories (165 checks, 8 December 2026). [Darla Brown](https://zenodo.org/records/25246277) signed a reproduction of the frozen KSR-81R engine (15 December 2026; raw output not public yet). Neither covered this repository.
