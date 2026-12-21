# Research Log — PC-014876

## 1. Duplicate and Literature Check

- Checked GitHub issues on `OpenRSI-Foundation/physics-commons` (`--state all`) for `PC-14876`, `PC-014876`, `planar Anderson`, and `14876`: zero matches.
- Checked `accepted.json` and live `commons_contributions.json`: `PC-14876` absent (0 matches).
- Checked primary literature directly:
  - `arXiv:1807.03031` (Bourgade 2018 survey), `arXiv:2506.06468` (Black–Drogin–Hernández 2025, Theorems 1.1 and 1.3: Gaussian disorder, quantum diffusion and finite-volume delocalization), `arXiv:2609.24426` (Lai–Yang 2026: 2D random band matrices).
  - `arXiv:math-ph/0405018` (`lyap2.tex`, Schulz-Baldes 2004, *GAFA* 14, 1089–1117): verified exact labels `theo-main` (Theorem 1), `theo-Lyapsum` (Theorem 2), `theo-Lyapasymp` (Theorem 3), `lem-matrixel` (Lemma 1), `lem-lagrangian` (Lemma 2), `lem-osci` (Lemma 3). Noted the author's explicit remark that the main deficiency of the paper is lack of control of the error term in strip width $L$ and energy $E$.
  - `arXiv:cond-mat/0405125` (`paper.tex`, Römer–Schulz-Baldes 2004, *EPL* 68, 247–253): verified Eq. (7) (`eq-lyapexpansympgeneral`).
  - `arXiv:0910.5808` (`randphase.tex`, Römer–Schulz-Baldes 2010, *J. Stat. Phys.* 140, 122–153): verified Lemma 1 (`lem-secondmoments`).
  - Web search confirmed no published erratum or corrigendum to Schulz-Baldes (2004) or Römer–Schulz-Baldes (2004).

## 2. Discovery of the Error in Schulz-Baldes (2004)

While deriving an explicit quantitative version of the weak-disorder formula in the unitary frame representation $U = X + i Y \in \mathrm{U}(L)$, $S = \bar U U^* \in \mathrm{U}_{\mathrm{sym}}(L)$, expanding $\mathbb{E}_V[A_{LL}^2] = \frac{1}{2}\sum_m |(O H v_L)_m|^4 - \frac{1}{2}\operatorname{Re}\sum_m (O H v_L)_m^4$ in the complex DFT basis revealed three missing momentum-conserving terms absent from `arXiv:math-ph/0405018` Theorem 3 (`theo-Lyapasymp`) and `arXiv:cond-mat/0405125` Eq. (7):

1. Degenerate self-coupling: $+2 h_j^4 |z_j^+|^2 |z_j^-|^2$ for $1 \le j < L/2$.
2. Quarter-width Umklapp: $+2 h_{L/4}^4 \operatorname{Re}((z_{L/4}^+)^2 (\overline{z_{L/4}^-})^2)$ when $4 \mid L$ and $L/4 \in \mathcal{E}_c$.
3. Half-width Umklapp: $+8 h_j^2 h_k^2 \operatorname{Re}(z_j^+ \overline{z_j^-} z_k^+ \overline{z_k^-})$ when $2 \mid L$ and $1 \le j < k < L/2$ with $j + k = L/2$.

Tracing back to `lyap2.tex`, Lemma 1(ii)–(iv) asserts the expectation of the plane-wave factor equals $1$ unconditionally, which fails at $L = 3$ ($3/2, 1/2$), $L = 4$ ($2, 0$), $L = 6$ ($3/2, 1/2$), and $L = 8$ ($3/2, 1/2$).

## 3. Non-Certified Exploratory TMM Cross-Checks

*(The exploratory floating-point simulations below are **not** used in any proof or certified claim in `verify.py`.)*

### 3.1 Elliptic and hyperbolic Lyapunov sums at $E = 0.75$, $\lambda = 0.05$

Standard QR transfer-matrix runs (uniform and standard Gaussian potentials, single long trajectory per case; $4\times 10^5$ steps for $L = 3, 5$ and $2.5\times 10^5$ steps for $L = 8$):

- $L = 3$ (all elliptic, $S_{\mathcal{E}}^2/(8L) = 1.22050$, $0$ hyperbolic):
  - Uniform: $\lambda^{-2}\sum \gamma_p = 1.21482$, $\lambda^{-2}\gamma_3 = 0.20496$.
  - Gaussian: $\lambda^{-2}\sum \gamma_p = 1.23656$, $\lambda^{-2}\gamma_3 = 0.20014$.
- $L = 5$ ($L_e = 3, L_h = 2$, $S_{\mathcal{E}}^2/(8L) = 0.26985$, $-S_{\mathcal{H}}^2/(8L) = -0.24882$):
  - Uniform: elliptic sum$/\lambda^2 = 0.29048$, hyperbolic shift$/\lambda^2 = -0.26999$, $\lambda^{-2}\gamma_5 = 0.04941$.
  - Gaussian: elliptic sum$/\lambda^2 = 0.27771$, hyperbolic shift$/\lambda^2 = -0.23319$, $\lambda^{-2}\gamma_5 = 0.05117$.
- $L = 8$ ($L_e = 5, L_h = 3$, $S_{\mathcal{E}}^2/(8L) = 0.48282$, $-S_{\mathcal{H}}^2/(8L) = -0.54331$):
  - Uniform: elliptic sum$/\lambda^2 = 0.47921$, hyperbolic shift$/\lambda^2 = -0.48378$, $\lambda^{-2}\gamma_8 = 0.02882$.
  - Gaussian: elliptic sum$/\lambda^2 = 0.49033$, hyperbolic shift$/\lambda^2 = -0.59203$, $\lambda^{-2}\gamma_8 = 0.03752$.

### 3.2 Rao-Blackwellized check of the corrected $\mathcal{Q}_L$ formula

Comparing the exact conditional expectation $\mathbb{E}_V[A_{LL}^2]/4$ averaged over $4\times 10^4$ steps at $\lambda = 0.01$ (uniform law, $10^4$ burn-in steps) against both Schulz-Baldes's $\mathcal{Q}_L^{\mathrm{SB}}/(8L)$ and our corrected $\mathcal{Q}_L/(8L)$ (separated into `deg`, `umk_q`, and `umk_h` contributions):

| $(L, E)$ | $\langle \mathbb{E}_V[A_{LL}^2]/4\rangle$ | $\langle \mathcal{Q}_L/(8L)\rangle$ | Diff | $\langle \mathcal{Q}_L^{\mathrm{SB}}/(8L)\rangle$ | SB Error | `deg` | `umk_q` | `umk_h` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $(3, 0.75)$ | $0.229554$ | $0.229577$ | $-2.36\times 10^{-5}$ | $0.181270$ | $+0.048283$ | $+0.04831$ | $0$ | $0$ |
| $(4, -0.50)$ | $0.068794$ | $0.068795$ | $-4.08\times 10^{-7}$ | $0.067208$ | $+0.001586$ | $+0.00363$ | $-0.00204$ | $0$ |
| $(6, 0.30)$ | $0.057765$ | $0.057758$ | $+7.24\times 10^{-6}$ | $0.057091$ | $+0.000675$ | $+0.00374$ | $0$ | $-0.00307$ |
| $(8, 0.75)$ | $0.029832$ | $0.029827$ | $+5.41\times 10^{-6}$ | $0.028491$ | $+0.001341$ | $+0.00112$ | $+0.00022$ | $0$ |
| $(12, 0.75)$ | $0.033213$ | $0.033216$ | $-2.84\times 10^{-6}$ | $0.032337$ | $+0.000876$ | $+0.00158$ | $+0.00023$ | $-0.00094$ |

*(Note: in the earlier single-trajectory $L = 3, \lambda = 0.02$ check, the raw martingale noise $\frac{\lambda}{2N}\sum A_{LL}$ had standard error $\sim 0.03\lambda^2$, which was confirmed directly on a $5\times 10^4$-step run: $\langle \log \mathcal{R}_{LL}\rangle/\lambda^2 = 0.145751$, Taylor$/\lambda^2 = 0.145799$, $\langle \frac{\lambda}{2} A_{LL}\rangle/\lambda^2 = -0.042300$, $\langle \frac{\lambda^2}{2}(B_{LL}-(A^2)_{LL})\rangle/\lambda^2 = -0.000974$, $\langle \frac{\lambda^2}{4} A_{LL}^2\rangle/\lambda^2 = 0.189074$, remainder$/\lambda^2 = -4.80\times 10^{-5}$.)*

## 4. Verification Debugging Notes

- Caught and fixed `abs(acb) ** 2` returning `nan` in `flint` for a zero-containing ball ($m = 0$ for $\sin(2\pi m/3)$); replaced with `pl.real * pl.real + pl.imag * pl.imag`.
- Caught and fixed a mental-arithmetic fraction typo in `c_tay_all_E` (`12587/1875 + 2515/12 = 540741/2500`, verified by `fractions.Fraction`).
- Verified exact `theorem_no` / `lemma_no` labels directly from downloaded `arXiv:math-ph/0405018` (`lyap2.tex`) and `arXiv:cond-mat/0405125` (`paper.tex`): corrected `theo-Lyapasymp` from "Theorem 2" to "Theorem 3" before finalizing.
- Applied 6 independent-referee fixes (after initial audit passed all theorems, counterexamples, `flint.arb` bounds, rounding, determinism, and leak checks):
  1. Fixed sign in `T(n) = T_0 [[I,0],[+lam V, I]]` and `M_0^{-1} T(n) M_0 = R(I - lam P(n))` with `P(n) = -B O^t V(n) O A` (and matching comments in `verify.py`), noting invariance of all laws under `V -> -V`.
  2. Fixed Theorem 1 Fatou step: using `P(n)^2 = 0` (`||(I+lam P)^{-1}|| <= 1+lam||P||`), set `Y_N := sum_H eta_l + (L/N) sum log(1+lam||P(n)||)` so `|X_N| <= Y_N`, and applied Fatou to `X_N + Y_N >= 0`.
  3. Clarified `arXiv:math-ph/0405018` (`lambda`, unit-variance `v`) vs `arXiv:cond-mat/0405125` (`w`, `v in [-1/2,1/2]`, and line 172's *"For simplicity, let us also choose L even"* while specializing Eq. (7) to `L = 1`) in `proof.md`, `README.md`, and `candidate.json`.
  4. Stated the finite-`N` bound `|N^{-1} sum E[-1/2 log(1+x_n)] - (lam^2/8L)<Q_L>_N| <= C_L lam^4 + lam^2 B_L/N` explicitly in Theorem 4B and passed along a subsequence attaining `limsup_N <Q_3^SB>_N` in Theorem 4C.
  5. Added the explicit `O(t_n^3)` expansion `D_c^{-1} v_{c,n} = v_{c,n-1} + lam delta v_L + lam^2 B_2 + R_{3,n}` on `{t_n <= 1/7}` and `2||h||_inf + C''(t_n+t_n^2) <= C''' t_n^3` on `{t_n > 1/7}` in Theorem 4C (noting `df = 0` on `{f=0}` and `d rho_1 = 0` on `{rho_1=0}` kill `B_2`).
  6. Added the explicit 1-line check for `sin k_1 != 0` in the exponential-boost remark of Section 6 (`g'(2 cosh beta) = 4 sech beta - 2a < 0` on `[a, 2 cosh beta]`, and `a(2 cosh^2 beta - 1) > 2 cosh beta` on `[0, a]`).
- Re-ran `python3 -B verify.py`, confirmed exit 0, byte-identical `check_output.txt`, valid JSON, and zero leaks.

## 5. Revision 1 (`comment-7917782081`)

Re-read `arXiv:math-ph/0405018` (`lyap2.tex`, lines 193–215, 311–312, 840, 2311, 2347–2349) and `arXiv:cond-mat/0405125` (`paper.tex`, lines 172, 318–328) directly and addressed all three review items:

1. **Theorem 4C (Eq. (3) printed index range and distinct-channel condition).** Verified directly in `lyap2.tex` line 211 that Eq. (3) (`eq-hypothesis`) prints $k, l, m, j = 1, \dots, \lfloor (L+1)/2 \rfloor$, which for $L = 3$ equals $\{1, 2\}$ (omitting $l = 0$ and duplicating the reflected pair with $\eta_1 = \eta_2$, producing 12 literal violations including $e^{i(\eta_1 - \eta_2)} = 1$; indeed every odd $L \ge 3$ with elliptic mode $(L-1)/2$ fails that literal typo, contradicting lines 311–312 while lines 840, 2311, and 2347–2349 use the distinct channels $0, \dots, L_c = \lfloor L/2 \rfloor$). Removed the "verbatim" claim, explicitly stated the distinct-channel Main hypothesis $\{0, 1\}$ used in Theorem 4C (and noted that no even-$L$ asymptotic counterexample to Theorem 3 under $1, \dots, L/2$ is supplied, while Theorem 4A refutes Lemma 1(ii)–(iv) and Lemma 3(ii) directly at even $L = 4, 6, 8$), and certified the 12 literal failures, distinct-channel gaps $\ge 0.9682458365$ / $\ge 0.7609396643$, and all-sign gap $|e^{i(c_0\eta_0 + c_1\eta_1)} - 1| \ge 0.0507567882$ ($0 < |c_0|+|c_1| \in \{2, 4\}$) in `verify.py`.
2. **Theorem 2(3) (finite-time singular-value comparison and non-existence example).** Restated Theorem 2(3) as a uniform finite-time Courant–Fischer singular-value comparison $C^{-1}\sigma_k(D_N) \le \sigma_k(\Phi_N) \le C\sigma_k(D_N)$ for arbitrary bounded potentials $|V_{n,m}| \le M$ (with explicit $\pm \frac{L_h \log C}{N}$ and $\pm \frac{\log C}{N}$ logarithmic bounds), yielding equality of $\liminf$/$\limsup$ growth rates and equality of Lyapunov limits wherever they exist — including almost surely for i.i.d. (or stationary ergodic) bounded disorder by Oseledets' theorem. Certified the referee's deterministic non-existence example $(L, E, M, \lambda) = (5, (\sqrt{5}-1)/2, 1, 1/100)$ in `verify.py` ($\lambda_{\mathrm{sep}} \ge 0.0284700655 > 0.01$, constant $+1$ reduced growth rate $0$, period-two $(+1, -1)$ reduced growth rate $\operatorname{arcsinh}(1/200) \in [0.0049999791, 0.0049999792]$).
3. **Theorem 4B & 4C (inverse Gram identity and frame-conjugated $\widetilde{A}_n, \widetilde{B}_n, \widetilde{\Delta}_n$).** Defined $\widetilde{\Delta}_n := U_{n-1}^* \Delta_n U_{n-1} = \lambda \widetilde{A}_n + \lambda^2 \widetilde{B}_n$ with $\widetilde{A}_n := U_{n-1}^* A_n U_{n-1} = -(X_{n-1}^t W_n Y_{n-1} + Y_{n-1}^t W_n X_{n-1})$ and $\widetilde{B}_n := U_{n-1}^* B_n U_{n-1} = X_{n-1}^t W_n^2 X_{n-1}$ in Section 4 (noting unitary invariance for Theorem 3). Corrected the inverse Gram identity in Theorem 4B to $\|\tilde v_n\|^2 = v_{n-1}^*(I_L + \Delta_n)^{-1} v_{n-1} = e_L^t(\mathcal{R}_n^t \mathcal{R}_n)^{-1} e_L = e_L^t(I_L + \widetilde{\Delta}_n)^{-1} e_L$, consistently propagated $\widetilde{A}_n, \widetilde{B}_n, \widetilde{\Delta}_n$ (and DFT-conjugated $A_{c,n}, B_{c,n}$ and explicit $B_2$) through Steps 1–3 of Theorem 4B and the proof of Theorem 4C, and fixed the phase sign $e^{-2i\eta_r}$, $e^{-i(\eta_{s_1}+\eta_{s_2}+\eta_{s_3}+\eta_{s_4})}$ and Step 2 index notation $s_1+s_2+s_3+s_4 \equiv 0 \pmod L$. Expanded `verify.py` to test all frame-conjugated identities, DFT expansions, one-step phase rotation, and `alpha_n` to $< 10^{-13}$ (while confirming unconjugated $e_L^t(I_L + \Delta_n)^{-1} e_L$ differs by $> 10^{-3}$).

Re-ran `sh verify.sh` (deterministic byte-exact replay, exit 0) and updated `check_output.txt`.
