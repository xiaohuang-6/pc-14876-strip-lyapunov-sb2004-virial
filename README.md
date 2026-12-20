# PC-014876 — Partial Results Package

Rigorous, self-contained partial results for **PC-014876** (*Exponential weak-disorder localization length in the planar Anderson model*):

- **Theorem 1:** Universal all-$\lambda$, all-$L \ge 3$, all-non-parabolic-$E$ upper bound on the Lyapunov sum $\sum_{p=1}^L \gamma_p(L, E, \lambda) \le \sum_{l \in \mathcal{H}} \eta_l + \frac{L}{2}\log(1 + \lambda^2 \bar b^2)$ for any i.i.d. centered unit-variance law (including $\mathrm{Unif}[-\sqrt{3}, \sqrt{3}]$ and $\mathcal{N}(0, 1)$), with no non-resonance hypothesis.
- **Theorem 2:** Exact deterministic symplectic hyperbolic–elliptic reduction $K_n \in \mathrm{Sp}(2L, \mathbb{R})$ isolating a reduced elliptic cocycle $\widetilde{T}(n) \in \mathrm{Sp}(2L_e, \mathbb{R})$ with exact equality $\gamma_{L_h+j} = \gamma_j(\widetilde{\Phi})$ for bounded disorder $|V| \le M$ and $0 < \lambda \le \frac{1-\alpha}{6\kappa M}$.
- **Theorem 3:** Explicit non-asymptotic $\mathcal{O}(\lambda^4)$ Lyapunov-sum expansion in the all-elliptic regime for any law with $\mathbb{E}[V] = \mathbb{E}[V^3] = 0$, $\mathbb{E}[V^2] = 1$, $\mathbb{E}[V^4] < \infty$, with `flint.arb`-certified constants $C_{\mathcal{E}}$.
- **Theorem 4:** Exact rational counterexamples refuting Lemma 1(ii)–(iv) and Lemma 3(ii) of H. Schulz-Baldes (`arXiv:math-ph/0405018`; *GAFA* 14, 1089–1117, 2004), including even widths $L = 4, 6, 8$; the exact corrected finite-$N$ and asymptotic formula for $\gamma_L$ including degenerate self-coupling, quarter-width Umklapp ($j = L/4$), and half-width Umklapp ($j + k = L/2$) terms with explicit $\mathcal{O}(\lambda^4)$ remainder $C_L$; and a rigorous 6-line compactness + 3-step algebraic disproof of Theorem 3 (`theo-Lyapasymp`) of `arXiv:math-ph/0405018` at $(L, E) = (3, 3/4)$ (and of Eq. (7) of `arXiv:cond-mat/0405125` viewed as its general odd/even restatement, noting `cond-mat/0405125` chooses $L$ even "for simplicity" while specializing Eq. (7) to $L = 1$; exact Haar RPP discrepancy $4/135$).
- **Theorem 5:** Deterministic 2D Mourre–virial lower bound $\sigma_1(u) + \sigma_2(u) \ge \frac{4 - (||E'| - 2| + \lambda M)^2}{4\lambda M}$ for every normalized $\ell^2(\mathbb{Z}^2)$ eigenfunction with $|x| u \in \ell^2(\mathbb{Z}^2)$ under $|V_x| \le M$ and $0 < \lambda M < \min(|E'|, 4 - |E'|)$.

*(This package does **not** prove or disprove the full $\mathbb{Z}^2$ exponential scaling conjecture $c(E)\lambda^{-2} \le \log\ell(u) \le C(E)\lambda^{-2}$ of PC-014876.)*

## Files

- `proof.md` — Complete self-contained proofs and certified summary tables.
- `verify.py` — Deterministic exact (`fractions.Fraction` + `flint.arb`, outward decimal rounding) verifier and algebraic identity checker.
- `check_output.txt` — Exact deterministic stdout of `python3 -B verify.py`.
- `log.md` — Literature check, discovery notes, exploratory numerical cross-checks (clearly separated from certified claims), and verification log.
- `candidate.json` — Structured summary of the candidate claim and verified results.

## Verification

Requires Python 3 with `python-flint`, `numpy`, and `scipy`:

```sh
python3 -B verify.py
```

Exit code 0 prints the deterministic JSON certificate matching `check_output.txt`.

## Reproduction and provenance

Run `sh verify.sh` in this directory. The recorded output is in [check_output.txt](check_output.txt). The derivation is in [proof.md](proof.md) and the research summary in [log.md](log.md).

[Timestamped research trajectory](trace/events.jsonl) includes the recoverable research tool calls, their outputs and final verification. Each row is one pair. Timestamps are in UTC. Earlier screening results need not be part of the proof. Event names beginning with A refer to Antigravity and C to Codex. The last row records a fresh run of the packaged check. Failed attempts are retained where logged. The source harness may have truncated output. External works may be represented by their locators. Private conversation, internal reasoning, unrelated operations, local identifiers and access details are excluded or redacted. Historical commands depend on session state and should not be executed.

Original text and data are offered under CC BY 4.0 and original code under Apache-2.0. External sources remain subject to their own terms.
