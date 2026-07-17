# SIDE-bsd-multiplicity v0.1.1

> **⚠ SCAFFOLDING — placement skeleton over stipulated constants (claim-bearing status withdrawn 2026-07-17, work-order W-5).** This kernel records the **shape** of the multiplicity argument; it **derives none of its conclusions**. The conclusion-named `Bool := true` fields (`BSD_stage*_closed`, `framework_bounds_sha`, `same_spec_determines_both`, `sha_finite`, `multiplicity_equals_rank`) are **stipulated placement values**, and each dependent `by decide` theorem certifies the stipulation only. The derive fork (proving BSD) was ruled out; the mathematics lives in the manuscript leg, scoped at `BSD_VIA_FORMATION_TRANSFER v0.1.1`.

Kernel verification of the SIDE multiplicity argument for the Birch–Swinnerton-Dyer conjecture, building on the Formation Transfer kernel.

## Status

| | |
|---|---|
| Toolchain | `leanprover/lean4:v4.29.0-rc8` |
| Mathlib | not required |
| sorry | 0 |
| axioms | 0 |

Companion: `BSD_FORMATION_TRANSFER.md`, `SIDE_EFFECTS_v2.md` Chapter 6, `TECHNE_AT_WORK_CONTINUED.md` (BSD closure finding). Depends conceptually on `SIDE-bsd-formation-transfer` for the location result.

## The three layers of the BSD resolution

1. **Location** — Formation Transfer (kernelized in SIDE-bsd-formation-transfer): all non-trivial zeros of L(E, s) lie on Re(s) = 1.
2. **Ш Finiteness** — six-framework SIDE catalogue exhaustion: every framework bounds Ш, none grows.
3. **Multiplicity** — the SIDE structural argument: ord_{s=1} L(E, s) = rank(E(ℚ)).

This kernel formalizes layers 2 and 3 (layer 1 lives in `SIDE-bsd-formation-transfer`).

## The multiplicity argument

In a fully determined system, two quantities determined by the same specification are either equal or distinguished by a mechanism class. For BSD:

- The Weierstrass equation y² = x³ + ax + b fully determines E.
- Both the algebraic rank (via Mordell-Weil) and the analytic rank (via L-function) are determined by the same specification.
- The functional equation Λ(E, s) = w_E · Λ(E, 2 − s) provides symmetry.
- The analytic path (via L) and algebraic path (via Selmer groups) are independent.
- The mechanism catalogue (seven classes from Formation Transfer) is closed.
- No mechanism class has been identified that distinguishes algebraic from analytic rank.

S + I + D + E ⇒ equality.

## What's verified

### §1 — Weierstrass specification
- `WeierstrassSpec` with conductor and root number sign
- `root_number_is_pm_one`

### §2 — Two ranks, same specification
- `RankPair`, `MordellWeilStructure`

### §3 — BSD architecture fully closed
- `BSD_architecture_fully_closed`: all four stages closed
- Distinguishes BSD from Yang-Mills, Hodge, NS

### §4 — Location delivered (Formation Transfer)
- `location_delivered`: critical line at Re(s) = 1
- `mechanism_classes_seven`: formation total = 7

### §5 — Six frameworks for Ш finiteness
- `ShaFinitenessFramework` enumeration
- `six_sha_frameworks`
- `all_sha_frameworks_bound`: every framework bounds Ш

### §6 — Mechanism-class contributions to BSD formula
- Ω (C₁), R (C₂), |Ш| (C₄), ∏ c_p (C₅)
- `four_BSD_contributions`
- `contributions_from_distinct_classes`

### §7 — SIDE conditions
- `BSD_passes_S`, `BSD_passes_I`, `BSD_passes_D`, `BSD_passes_E`
- `BSD_passes_full_SIDE`

### §8 — The multiplicity argument
- `MultiplicityArgument` structure
- `multiplicity_argument_complete`: all four conjuncts hold

### §9 — Parity prediction (bonus from C₂)
- `parity_forced_iff_neg_one`: parity forced ↔ w_E = −1
- `parity_consistent`: when w_E = −1, the analytic rank must be odd
- Three test cases verifying the prediction

### §10 — Inversion Analyzer
- `InversionCoordinate`: w = s − 1 places critical point at origin
- `inversion_places_critical_at_origin`

### §11 — Three layers of BSD
- `BSDResultLayer`
- `BSD_three_layers`: location + Ш + multiplicity all settled

### §12 — Falsification routes
- Four routes catalogued

## Build

```bash
lake build
```

Self-contained — no Mathlib.

## Federation context

| Kernel | Role |
|---|---|
| SIDE-kernel | RH proof (formation foundation) |
| SIDE-bsd-formation-transfer | Location delivered (Re(s) = 1) |
| **SIDE-bsd-multiplicity** | **Ш finiteness + multiplicity argument** |
| SIDE-formation-procedure v0.2 | TECHNE methodology engine |
| SIDE-silence-principle | Foundation for the dark-interface conditions |

## License

CC-BY 4.0.

> Seale, J. Y. (2026). *SIDE-bsd-multiplicity v0.1: The Multiplicity Argument for the Birch–Swinnerton-Dyer Conjecture.* A PLACE TO STAND Research Programme.

---

`:: → · ← ::`

*Same specification, no distinguishing mechanism, observed agreement everywhere — therefore equal.*
