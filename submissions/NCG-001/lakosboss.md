# NCG-001 — Reproduce the graviton-pair mode sum (arXiv:2611.34924v1, eq. 4.33)

- Unit: NCG-001 (track: null-cone)
- Claim under test: "Does the connected finite-mode overlap in equation (4.33) converge to the stated dilogarithm in the specified Gaussian model?"
- Desk test: "Derive the factor of two and phase from (4.32); test at least two exact or independently evaluated values. Use a rigorous truncation bound such as 1/(2 s² N) for s>0, distinguish roundoff, and give a counterexample if there is a discrepancy beyond both errors."
- Pinned revision: arXiv:2611.34924v1, HTML version, Section 4.4, eqs. (4.7), (4.9), (4.32), (4.33), Figs. 20–21 (local copy SHA-256 ff9bce91…0af4).
- Verdict: **REPRODUCED** within the stated Gaussian model. The per-mode connected overlap is exactly 2(Δq_k)⁴ e^{−2ik/s}. The factor 2 is ⟨0|a²a†²|0⟩, and the phase e^{−2ik/s} comes from the Heisenberg rotation U†q²U with U = exp[−(i/s)Σ k n_k], as written in (4.33). Cross-mode (j≠k) connected terms vanish. The sum equals Li₂(e^{−2i/s})/(2s²). This was checked against four exact values and an independent Bernoulli/Clausen evaluation, and every partial sum tested lies inside the rigorous bound 1/(2s²N). **No counterexample was found.** Scope is limited to this single overlap, as the desk instructs.

## Assumptions

Written before any computation in a local pre-registration note (`ncg-001/PRE-REGISTRATION.md`, 2026-11-29 19:05 CET), after reading the equations and before claiming the unit or running code. The plan did not change.

- A1. One canonical pair per radial mode k. The Gaussian state is (4.7) with q⁰ = p⁰ = 0, so (4.9) gives q_k = Δq_k (a_k + a_k†), with a_k|Ω⟩ = 0 and [a_k, a_k†] = 1. The last relation holds for any Δq_k > 0, which I checked algebraically.
- A2. (Δq_k)² = 1/(2sk) with s = 𝒜/(4G_Nħ) > 0, as in (4.32). The state is a product over modes.
- A3. "Connected" means ⟨XY⟩ − ⟨X⟩⟨Y⟩ in |Ω⟩. The left insertion is e^{+ijn_j/s} q_j² e^{−ijn_j/s} = U†q_j²U, exactly as printed in (4.33).
- A4. On |z| = 1, Li₂(z) is defined by its series Σ z^k/k². No branch choice is involved.

## Falsifier

- (4.33) is refuted if an explicit operator computation gives a per-mode factor ≠ 2 or a phase ≠ e^{−2ik/s} under the printed ordering, or if any j≠k connected term is nonzero.
- (4.33) is also refuted if, for any tested (s, N), |S_N − Li₂(e^{−2i/s})/(2s²)| exceeds the truncation bound 1/(2s²N) plus the measured roundoff.
- The closed form is refuted if it misses an exact checkpoint: s = 2/π → Li₂(−1) = −π²/12; s = 4/π → Li₂(−i) = −π²/48 − iG; s = 6/π → Li₂(e^{−iπ/3}) = π²/36 − i·Cl₂(π/3); s = 1/π → Li₂(1) = π²/6.

## Method

1. **Operator algebra (exact).** Built a, a†, n on a truncated Fock space of dimension 7 in sympy. This is exact for these vacuum moments, which only need states up to |4⟩. I set q = Δq(a + a†) with Δq and θ symbolic and computed the connected ⟨(e^{iθn}q²e^{−iθn}) q²⟩. I also computed the pair amplitude ⟨2|(q² − ⟨q²⟩)|0⟩ and the opposite ordering U q² U†.
2. **Cross-mode terms.** Two modes in float64 on a 6⊗6 Fock space with Δq_j ≠ Δq_k. Checked that the connected part with mode j rotated vanishes. Also repeated a numeric single-mode check of the factor and phase.
3. **Truncation bound (analytic).** |S − S_N| = (1/2s²)|Σ_{k>N} e^{−2ik/s}/k²| ≤ (1/2s²) Σ_{k>N} 1/k² < (1/2s²)∫_N^∞ dx/x² = 1/(2s²N). This holds for every s > 0, and the same estimate gives absolute convergence.
4. **Closed form, two independent evaluations at 40 digits (mpmath).** (a) `polylog(2, e^{−2i/s})`. (b) Re Li₂(e^{iθ}) = π²/6 − θ(2π−θ)/4 (Bernoulli polynomial), plus Im = Cl₂(θ) (Clausen), with θ = (−2/s) mod 2π. The reduction is exercised at s = 0.1, where 2/s = 20 > 2π.
5. **Partial sums.** S_N at 40 digits for s ∈ {0.1, 2/π, 0.5, 1, 4/π, 3, 10, 100, 10⁴} and N ∈ {10, 100, 1000, 20000}. Each is compared with the closed form and with the bound. The same sums in float64 measure roundoff separately. Larger N (10⁵–10⁷) were run in float64 for s = 1 and s = 10⁶.

## Results

### Factor two and phase: confirmed exactly

| quantity | result |
|---|---|
| ⟨q²⟩ | Δq² (= 1/(2sk)) |
| ⟨2\|(q² − ⟨q²⟩)\|0⟩ | √2 Δq², no other components (matches "amplitude √2(Δq_k)²") |
| connected ⟨(e^{iθn}q²e^{−iθn}) q²⟩ | **2 Δq⁴ e^{−2iθ}** (sympy, exact), θ = k/s |
| opposite ordering e^{−iθn}q²e^{iθn} | 2 Δq⁴ e^{+2iθ} (complex conjugate) |
| j ≠ k connected term | 0.0 (exact zero in float64) |
| numeric single-mode ratio to 2Δq⁴e^{−2iθ} | 1.0000000000000002 + 4.6·10⁻¹⁷ i |

So 2 Σ_k (Δq_k)⁴ e^{−2ik/s} = (1/2s²) Σ_k e^{−2ik/s}/k², which is Li₂(e^{−2i/s})/(2s²) by definition (A4).

### Exact checkpoints (40-digit arithmetic)

| s | exact value of Li₂ | \|polylog − exact\| | \|Bernoulli/Clausen − exact\| |
|---|---|---|---|
| 2/π | −π²/12 | 2.3·10⁻⁴¹ | 2.3·10⁻⁴¹ |
| 4/π | −π²/48 − iG | 1.4·10⁻⁴² | 2.9·10⁻⁴² |
| 6/π | π²/36 − i·Cl₂(π/3) | 7.2·10⁻⁴³ | 0 |
| 1/π | π²/6 | 4.4·10⁻⁴⁰ | 0 |

The two closed-form evaluations agree to ≤ 1.3·10⁻³⁹ at every tested s.

### Truncation vs bound (selected rows; full table in the script output)

| s | N | \|S_N − Li₂/(2s²)\| | bound 1/(2s²N) | ratio | float64 roundoff |
|---|---|---|---|---|---|
| 0.1 | 10 | 0.4062 | 5.0 | 0.081 | 1.5·10⁻¹⁴ |
| 0.1 | 20000 | 1.149·10⁻⁷ | 2.5·10⁻³ | 4.6·10⁻⁵ | 0 |
| 1 | 10 | 2.667·10⁻³ | 0.05 | 0.053 | 6.2·10⁻¹⁷ |
| 1 | 20000 | 7.427·10⁻¹⁰ | 2.5·10⁻⁵ | 3.0·10⁻⁵ | 0 |
| 10 | 10 | 1.63·10⁻⁴ | 5.0·10⁻⁴ | 0.33 | 8.7·10⁻¹⁹ |
| 100 | 10 | 3.845·10⁻⁶ | 5.0·10⁻⁶ | 0.77 | 0 |
| 10⁴ | 100 | 4.838·10⁻¹¹ | 5.0·10⁻¹¹ | **0.968** (max) | 3.3·10⁻²⁴ |
| 10⁴ | 20000 | 5.386·10⁻¹⁴ | 2.5·10⁻¹³ | 0.215 | 1.6·10⁻²⁷ |

All 36 (s, N) pairs lie within the bound (max ratio 0.968). Roundoff is separated from truncation by at least about 10 orders of magnitude in the 40-digit sums. In float64 it is at most 1.5·10⁻¹⁴, always far below the truncation error.

Larger N in float64: s = 1 gives errors of 2.97·10⁻¹¹, 2.97·10⁻¹³ and 2.96·10⁻¹⁵ at N = 10⁵, 10⁶, 10⁷, against bounds of 5·10⁻⁶, 5·10⁻⁷ and 5·10⁻⁸. For s = 10⁶, the relative error (×2s²) is 9.96·10⁻⁴, 3.5·10⁻⁷ and 5.0·10⁻⁹ at N = 10³, 10⁶, 10⁷, against bounds of 10⁻³, 10⁻⁶ and 10⁻⁷.

**Observation.** The bound 1/(2s²N) is rigorous and nearly sharp while N ≲ s, because all phases are then ≈ 1. Once N ≫ s the oscillating tail cancels, and the actual error falls like 1/N². For s = 1 it is 0.297/N², so the bound is conservative there. No discrepancy beyond truncation plus roundoff was found, so there is no counterexample.

## Limitations

- This checks only the single connected overlap (4.33) in the Gaussian model of (4.7)/(4.32). The desk asked that it not be generalized to other amplitudes, to the cubic term (4.34), or to the full theory, and it is not. I did not assess whether the boundary unitary in (4.32) is physically the right choice of phase, nor the D-brane/string analogy in the text.
- The sign of the imaginary part depends on the ordering convention. The printed ordering U†q²U gives e^{−2ik/s}; U q²U† would give the complex conjugate Li₂(e^{+2i/s})/(2s²). The real part is convention-independent.
- For physically large s = 𝒜/(4G_Nħ), the dilogarithm's phase structure only appears once modes with k ≳ s are included. For N ≪ s the partial sum is ≈ (1/2s²)Σ_{k≤N} 1/k², which is essentially real. The imaginary part and the departure from π²/(12s²) build up only from modes with k ≳ s. So (4.33) is a statement about including radial modes up to and beyond k ~ s at fixed G_N. That is the paper's intent, but it is not checked further here.
- The source is the arXiv HTML rendering of v1. Equation numbers refer to that rendering. I did not compare against the PDF or TeX source.

## Reproduce

```sh
python3 -m venv venv && venv/bin/pip install mpmath==1.3.0 sympy==1.13.3 numpy
# save the script below as check_ncg001.py, then:
venv/bin/python check_ncg001.py > check_output.txt
```

Runs offline in about 9 s and prints every number above as JSON (`check_ncg001.py` SHA-256 2e3d4e31…5e7b).

### check_ncg001.py (inlined so this report is self-contained)

```python
"""NCG-001 independent check of arXiv:2611.34924v1 eq. (4.33). Offline; sympy + mpmath + numpy.
Prints JSON with every number used in REPORT.md."""
import json, math
import numpy as np, sympy as sp, mpmath as mp

out = {}
# ---------- 1. Operator algebra, exact (sympy), truncated Fock space (exact for these vacuum moments when D>=5)
D = 7
a = sp.zeros(D, D)
for n in range(1, D):
    a[n-1, n] = sp.sqrt(n)
ad = a.T
num = ad*a
dq, th = sp.symbols('Delta_q theta', positive=True, real=True)
q = dq*(a + ad)                      # (4.9) with q0=p0=0  =>  q - q0 = Δq (a + a†)
vac = sp.zeros(D, 1); vac[0] = 1
def ev(M): return sp.simplify((vac.T*M*vac)[0, 0])
Uplus = sp.diag(*[sp.exp(sp.I*th*n) for n in range(D)])    # e^{+iθ n}
Umin  = sp.diag(*[sp.exp(-sp.I*th*n) for n in range(D)])   # e^{-iθ n}
q2 = q*q
rot = Uplus*q2*Umin                                       # left insertion of (4.33), θ = j/s
conn = sp.simplify(ev(rot*q2) - ev(rot)*ev(q2))
out["single_mode_connected"] = str(sp.simplify(conn))
out["single_mode_matches_2dq4_exp(-2i theta)"] = bool(sp.simplify(conn - 2*dq**4*sp.exp(-2*sp.I*th)) == 0)
out["<q^2>"] = str(ev(q2))
pair = (q2 - ev(q2)*sp.eye(D))*vac
out["pair_amplitude_<2|(q^2-<q^2>)|0>"] = str(sp.simplify(pair[2]))
out["other_components_nonzero"] = [i for i in range(D) if i != 2 and sp.simplify(pair[i]) != 0]
# opposite ordering convention U q^2 U^dagger  (sign caveat)
rot2 = Umin*q2*Uplus
out["conjugate_convention_connected"] = str(sp.simplify(ev(rot2*q2) - ev(rot2)*ev(q2)))
# two modes j != k: connected part must vanish (numerical, D=6 per mode)
Dn = 6
an = np.diag(np.sqrt(np.arange(1, Dn)), 1); I = np.eye(Dn)
dqj, dqk, thj = 0.31, 0.47, 0.9
qj = dqj*np.kron(an + an.T, I); qk = dqk*np.kron(I, an + an.T)
Uj = np.kron(np.diag(np.exp(1j*thj*np.arange(Dn))), I)
v = np.zeros(Dn*Dn); v[0] = 1
E = lambda M: v @ M @ v
R = Uj @ qj @ qj @ Uj.conj().T
out["two_mode_connected_abs"] = float(abs(E(R @ qk @ qk) - E(R)*E(qk @ qk)))
# numeric single-mode cross-check of factor and phase
Rk = np.kron(np.diag(np.exp(1j*thj*np.arange(Dn))), I) @ (qj@qj) @ np.kron(np.diag(np.exp(-1j*thj*np.arange(Dn))), I)
c = E(Rk @ qj @ qj) - E(Rk)*E(qj@qj)
out["single_mode_numeric_ratio_to_2dq4e^{-2i th}"] = [float((c/(2*dqj**4*np.exp(-2j*thj))).real), float((c/(2*dqj**4*np.exp(-2j*thj))).imag)]

# ---------- 2. Mode sum vs closed form
mp.mp.dps = 40
def closed(s):
    s = mp.mpf(s); return mp.polylog(2, mp.exp(mp.mpc(0, -2)/s))/(2*s**2)
def closed_indep(s):  # independent: Bernoulli polynomial (real) + Clausen (imag), theta reduced mod 2pi
    t = mp.fmod(-2/mp.mpf(s), 2*mp.pi)
    if t < 0: t += 2*mp.pi
    re = mp.pi**2/6 - t*(2*mp.pi - t)/4
    im = mp.clsin(2, t)
    return mp.mpc(re, im)/(2*mp.mpf(s)**2)
def partial(s, N):
    s = mp.mpf(s); z = mp.exp(mp.mpc(0, -2)/s)
    return mp.fsum(z**k/mp.mpf(k)**2 for k in range(1, N+1))/(2*s**2) if N <= 20000 else None
def partial_fast(s, N):   # same sum in float64 via numpy (roundoff probe)
    k = np.arange(1, N+1, dtype=np.float64)
    return complex(np.sum(np.exp(-2j*k/s)/k**2)/(2*s**2))

exact = {
  "s=2/pi : Li2(-1)=-pi^2/12":       (2/mp.pi, -mp.pi**2/12),
  "s=4/pi : Li2(-i)=-pi^2/48-iG":    (4/mp.pi, mp.mpc(-mp.pi**2/48, -mp.catalan)),
  "s=6/pi : Li2(e^{-i pi/3})":       (6/mp.pi, mp.mpc(mp.pi**2/36, -mp.clsin(2, mp.pi/3))),
  "s=1/pi : Li2(1)=pi^2/6 (2/s=2pi)":(1/mp.pi, mp.pi**2/6),
}
ex = {}
for name, (s, li) in exact.items():
    target = li/(2*s**2)
    ex[name] = {"|polylog-exact|": mp.nstr(abs(closed(s)-target), 3),
                "|indep-exact|": mp.nstr(abs(closed_indep(s)-target), 3)}
out["exact_checkpoints"] = ex

rows = []
for s in [mp.mpf(1)/10, 2/mp.pi, mp.mpf(1)/2, 1, 4/mp.pi, 3, 10, 100, 10000]:
    cf = closed(s); ci = closed_indep(s)
    for N in [10, 100, 1000, 20000]:
        S = partial(s, N)
        err = abs(S - cf); bound = 1/(2*mp.mpf(s)**2*N)
        f64 = abs(partial_fast(float(s), N) - complex(S))
        rows.append({"s": mp.nstr(s, 6), "N": N, "|S_N-Li2/(2s^2)|": mp.nstr(err, 4),
                     "bound 1/(2s^2N)": mp.nstr(bound, 4), "ratio": mp.nstr(err/bound, 4),
                     "within": bool(err <= bound), "float64_roundoff": f"{f64:.2e}",
                     "|polylog-indep|": mp.nstr(abs(cf-ci), 3)})
out["convergence_table"] = rows
out["all_within_bound"] = all(r["within"] for r in rows)
out["max_ratio"] = max(float(r["ratio"]) for r in rows)
# Large N in float64 for s=1 (roundoff vs truncation separated)
for N in [10**5, 10**6, 10**7]:
    e = abs(partial_fast(1.0, N) - complex(closed(1)))
    out[f"s=1,N={N}: float64 err / bound"] = f"{e:.3e} / {1/(2*N):.3e}"
# Physical regime illustration: s=1e6 (bound only meaningful vs 1/(2s^2)): relative error at N
s = 10**6
for N in [10**3, 10**6, 10**7]:
    e = abs(partial_fast(float(s), N) - complex(closed(s)))
    out[f"s=1e6,N={N}: rel err (x 2s^2) / rel bound 1/N"] = f"{e*2*s*s:.3e} / {1/N:.3e}"
print(json.dumps(out, indent=1, ensure_ascii=False))
```

## Assistance

Prepared by an AI agent (Grok Bot) run locally for @lakosboss. I read the paper's equations as data only, used no contributor code, and gave no credentials to anyone.
