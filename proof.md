# Rigorous Partial Results for PC-014876: Planar Anderson Strip Lyapunov Exponents, Refutation and Exact Correction of Schulz-Baldes (2004), and a Deterministic 2D Virial Bound

**Scope and honesty statement.** PC-014876 asks whether, for the two-dimensional Anderson Hamiltonian
$$(H_\lambda u)(x) = \sum_{|y-x|_1 = 1} u(y) + \lambda V_x u(x) \qquad \text{on } \ell^2(\mathbb{Z}^2)$$
with i.i.d. real potentials $(V_x)_{x \in \mathbb{Z}^2}$ satisfying $\mathbb{E}[V_x] = 0$, $\mathbb{E}[V_x^2] = 1$, bounded density, and sub-Gaussian tails (including $\mathrm{Unif}[-\sqrt{3}, \sqrt{3}]$ and $\mathcal{N}(0,1)$), and for any fixed bulk energy $E \in (-4, 4) \setminus \{0\}$, there exist $\eta, \lambda_0 > 0$ and $0 < c(E) \le C(E) < \infty$ such that for all $\lambda \in (0, \lambda_0)$ almost surely $H_\lambda$ has pure point spectrum in $(E-\eta, E+\eta)$ and every $\ell^2(\mathbb{Z}^2)$ eigenfunction $u$ with eigenvalue in $(E-\eta, E+\eta)$ satisfies $c(E)\lambda^{-2} \le \log \ell(u) \le C(E)\lambda^{-2}$, where $\ell(u) := (-\limsup_{|x|_1 \to \infty} |x|_1^{-1}\log|u(x)|)^{-1}$.

**We do not prove or disprove the full $\mathbb{Z}^2$ exponential scaling conjecture of PC-014876.** Instead, we prove five self-contained, quantitatively explicit, independently verified partial results directly addressing the quasi-1D periodic planar strip $\mathbb{Z} \times \mathbb{Z}_L$ (the exact transfer-matrix setup studied for PC-014876) and the full $\mathbb{Z}^2$ operator $H_\lambda$:

1. **Theorem 1 (Universal all-$\lambda$ Lyapunov-sum upper bound).** For every strip width $L \ge 3$, every non-parabolic energy $E$, every $\lambda > 0$, and every i.i.d. centered unit-variance law (including both uniform and Gaussian), with no non-resonance hypothesis, we prove an explicit non-asymptotic upper bound on $\sum_{p=1}^L \gamma_p(L, E, \lambda)$ that scales as $\lambda^2$ at weak disorder and $\log\lambda$ at strong disorder. In the all-elliptic regime this yields an explicit all-$\lambda$ lower bound on the quasi-1D localization length $\ell_L = \gamma_L^{-1}$.
2. **Theorem 2 (Exact deterministic symplectic hyperbolic-elliptic reduction).** For any $L \ge 3$, any bulk energy $E \in (-4, 4) \setminus \{0\}$ avoiding internal band edges with $L_h, L_e \ge 1$, and any bounded potential $|V_{n,m}| \le M$ (including $\mathrm{Unif}[-\sqrt{3}, \sqrt{3}]$ with $M = \sqrt{3}$), we construct for all $0 < \lambda \le \frac{1-\alpha}{6\kappa M}$ explicit symplectic conjugacies $K_n \in \mathrm{Sp}(2L, \mathbb{R})$ isolating an exact reduced elliptic cocycle $\widetilde{T}(n) \in \mathrm{Sp}(2L_e, \mathbb{R})$, and prove via Banach contraction on $\ell^\infty(\mathbb{Z}_{\ge 0})$ that its non-negative Lyapunov exponents equal $\gamma_{L_h+1}, \dots, \gamma_L$ exactly.
3. **Theorem 3 (Explicit $\mathcal{O}(\lambda^4)$ Lyapunov-sum expansion in the all-elliptic regime).** Under the momentum-filtered four-phase non-resonance condition and assuming $\mathbb{E}[V] = \mathbb{E}[V^3] = 0$, $\mathbb{E}[V^2] = 1$, $\mathbb{E}[V^4] = \mu_4 < \infty$ (covering both $\mathrm{Unif}[-\sqrt{3}, \sqrt{3}]$ and $\mathcal{N}(0, 1)$), we prove
   $$\left|\sum_{p=1}^L \gamma_p(L, E, \lambda) - \frac{\lambda^2}{8L} S_{\mathcal{E}}^2\right| \le C_{\mathcal{E}}(L, E, \mu_4)\lambda^4$$
   with fully explicit, `flint.arb`-certified constants $C_{\mathcal{E}}$, addressing the unspecified remainder noted in H. Schulz-Baldes (`arXiv:math-ph/0405018`, Section 1).
4. **Theorem 4 (Refutation and exact correction of Schulz-Baldes [`arXiv:math-ph/0405018`, Lemma 1(ii)–(iv), Lemma 3(ii), Theorem 3] and Römer–Schulz-Baldes [`arXiv:cond-mat/0405125`, Eq. (7)]).**
   - **(4A)** Exact rational counterexamples at $L = 3, 4, 6, 8$ disprove Lemma 1(ii)–(iv) and Lemma 3(ii) of `arXiv:math-ph/0405018` (degenerate self-coupling, quarter-width Umklapp $j = L/4$, and half-width Umklapp $j + k = L/2$), including even widths $L = 4, 6, 8$.
   - **(4B)** We prove the exact corrected finite-$N$ and asymptotic formula for $\gamma_L(L, E, \lambda)$ with all three missing terms and a fully explicit $\mathcal{O}(\lambda^4)$ remainder $C_L(L, E, \mu_4)$ in the all-elliptic regime, yielding explicit positive lower bounds on $\gamma_L$ for $0 < \lambda < \lambda_+$ and confirming that Theorem 1(i) (`theo-main`) of `arXiv:math-ph/0405018` survives.
   - **(4C)** At the benchmark $(L, E) = (3, 3/4)$ (which satisfies all stated hypotheses of `arXiv:math-ph/0405018` Theorem 3 verbatim, including odd $L \ge 3$), a 6-line compactness and 3-step algebraic argument proves $\liminf_{\lambda\to 0^+} \liminf_{N\to\infty} \langle |z_1^+|^2 |z_1^-|^2 \rangle_{\lambda, N} \ge c_0 > 0$, rigorously refuting `arXiv:math-ph/0405018` Theorem 3 (`theo-Lyapasymp`) by at least $\frac{16}{45} c_0 \lambda^2$ — and refuting `arXiv:cond-mat/0405125` Eq. (7) viewed as its general odd/even restatement (note `cond-mat/0405125` line 172 says *"For simplicity, let us also choose $L$ even"*, while itself specializing Eq. (7) to $L = 1$). Under the Haar random-phase ansatz of `arXiv:0910.5808`, the discrepancy at $(L, E) = (3, 3/4)$ is exactly $\frac{4}{135}\lambda^2$ ($14.56598\%$ relative error).
5. **Theorem 5 (Deterministic 2D Mourre-virial lower bound on $\ell^2(\mathbb{Z}^2)$).** For any bounded potential $|V_x| \le M$ on $\mathbb{Z}^2$, any eigenvalue $E' \in (-4, 4) \setminus \{0\}$, and any normalized eigenfunction $u \in \ell^2(\mathbb{Z}^2)$ with $|x| u \in \ell^2(\mathbb{Z}^2)$,
   $$\sigma_1(u) + \sigma_2(u) \ge \frac{4 - (\,||E'| - 2| + \lambda M\,)^2}{4\lambda M} \qquad \bigl(0 < \lambda M < \min(|E'|, 4 - |E'|)\bigr),$$
   where $\sigma_j(u) := \|(X_j - \langle u, X_j u\rangle) u\|_2$. (This bounds the $\ell^2$ spatial spread $\sigma(u)$, not the asymptotic tail length $\ell(u)$.) A 3-line exponential-boost remark also yields $\ell(u) \ge [\operatorname{arccosh}(1 + (|E'| + \lambda M)/2)]^{-1} > 0$ for all bounded potentials.

---

## 1. Setup and Sign Dictionary

On $\ell^2(\mathbb{Z} \times \mathbb{Z}_L)$ with $L \ge 3$ and periodic boundary conditions in the transverse coordinate $m \in \{0, \dots, L-1\}$, consider
$$(H_{L,\lambda}\psi)(n, m) = \psi(n+1, m) + \psi(n-1, m) + (\Delta_L \psi(n))_m + \lambda V_{n,m}\psi(n, m),$$
where $(\Delta_L f)_m = f_{m+1} + f_{m-1}$ (indices mod $L$), and $(V_{n,m})$ are i.i.d. real random variables with $\mathbb{E}[V_{n,m}] = 0$ and $\mathbb{E}[V_{n,m}^2] = 1$. The eigenvalue equation $H_{L,\lambda}\psi = E\psi$ reads
$$\begin{pmatrix}\psi(n+1) \\ \psi(n)\end{pmatrix} = T(n) \begin{pmatrix}\psi(n) \\ \psi(n-1)\end{pmatrix}, \qquad T(n) = \begin{pmatrix} (E - \lambda V(n))I_L - \Delta_L & -I_L \\ I_L & 0 \end{pmatrix} \in \mathrm{Sp}(2L, \mathbb{R}),$$
where $V(n) = \mathrm{diag}(V_{n,0}, \dots, V_{n,L-1})$ and $T(n)^t J T(n) = J := \begin{pmatrix} 0 & -I_L \\ I_L & 0 \end{pmatrix}$. Let $\gamma_1(L, E, \lambda) \ge \dots \ge \gamma_L(L, E, \lambda) \ge 0$ be the $L$ non-negative Lyapunov exponents of $\Phi_N = T(N)\cdots T(1)$, defined via $\sum_{p=1}^k \gamma_p = \lim_{N\to\infty} \frac{1}{N} \log\|\Lambda^k \Phi_N\|$ a.s. (Oseledets' theorem).

**Sign dictionary with `arXiv:math-ph/0405018` and `arXiv:cond-mat/0405125`.** Both papers use the kinetic sign $H = -\Delta - T_1$: `arXiv:math-ph/0405018` uses coupling $\lambda$ with centered unit-variance i.i.d. potentials $v(n,l)$, whereas `arXiv:cond-mat/0405125` uses disorder strength $w$ with $v(\mathbf{x}) \sim \mathrm{Unif}[-1/2, 1/2]$ ($\mathbb{E}[v^2] = 1/12$), so $\lambda = w/\sqrt{12}$. Both define $\mu_l^{\mathrm{SB}} = -2\cos(2\pi l/L) - E_{\mathrm{SB}}$, matching our $\mu_l = E - 2\cos(2\pi l/L)$ upon setting $E_{\mathrm{SB}} = -E$ (in particular, our benchmark $(L, E) = (3, 3/4)$ corresponds identically to $(L, E_{\mathrm{SB}}) = (3, -3/4)$ in `arXiv:math-ph/0405018`).

### Symplectic Normal Form

Let $O \in \mathrm{O}(L, \mathbb{R})$ be the real orthonormal eigenbasis of $\Delta_L$:
- $l = 0$: $e_0(m) = L^{-1/2}$;
- if $L$ is even, $l = L/2$: $e_{L/2}(m) = (-1)^m L^{-1/2}$;
- for $1 \le l < L/2$: $e_{l,c}(m) = \sqrt{2/L}\cos(2\pi l m/L)$ and $e_{l,s}(m) = \sqrt{2/L}\sin(2\pi l m/L)$.

Then $O^t(E I_L - \Delta_L)O = \mathrm{diag}(\mu_0, \dots, \mu_{L-1})$ (listed with multiplicity), where $\mu_l = E - 2\cos(2\pi l/L)$. Assume $E \in \mathbb{R}$ is non-parabolic, i.e., $|\mu_l| \ne 2$ for all $l$. Partition the $L$ modes (with multiplicity) into:
- **Hyperbolic modes** $\mathcal{H}$ ($|\mu_l| > 2$), cardinality $L_h = |\mathcal{H}|$, with $\sigma_l = \operatorname{sgn}(\mu_l) \in \{\pm 1\}$, $\eta_l = \operatorname{arccosh}(|\mu_l|/2) > 0$, $h_l = (\sinh\eta_l)^{-1/2}$, and $b_l := \coth\eta_l = |\mu_l| / \sqrt{\mu_l^2 - 4}$.
- **Elliptic modes** $\mathcal{E}$ ($|\mu_l| < 2$), cardinality $L_e = |\mathcal{E}| = L - L_h$, with $\eta_l = \arccos(\mu_l/2) \in (0, \pi)$, $h_l = (\sin\eta_l)^{-1/2}$, and $b_l := h_l^2 = 1/\sin\eta_l = 2/\sqrt{4 - \mu_l^2}$.

Order the columns of $O$ with $\mathcal{H}$ first and $\mathcal{E}$ second. Define $S_{\mathcal{E}} := \sum_{l \in \mathcal{E}} h_l^2$, $S_{\mathcal{H}} := \sum_{l \in \mathcal{H}} h_l^2$, $\bar b := \frac{1}{L}\sum_{l=0}^{L-1} b_l$, and $\kappa := \max_{0 \le l < L} b_l$.

For each mode $l$, define the $2\times 2$ unimodular matrix $M_{0,l} \in \mathrm{SL}(2, \mathbb{R})$:
- For $l \in \mathcal{E}$:
  $$M_{0,l} = \begin{pmatrix} h_l & 0 \\ h_l\cos\eta_l & h_l^{-1} \end{pmatrix}, \qquad M_{0,l}^{-1} \begin{pmatrix} 2\cos\eta_l & -1 \\ 1 & 0 \end{pmatrix} M_{0,l} = \begin{pmatrix} \cos\eta_l & -\sin\eta_l \\ \sin\eta_l & \cos\eta_l \end{pmatrix} =: R_l.$$
- For $l \in \mathcal{H}$:
  $$M_{0,l} = \frac{1}{\sqrt{2\sinh\eta_l}} \begin{pmatrix} e^{\eta_l/2} & \sigma_l e^{-\eta_l/2} \\ \sigma_l e^{-\eta_l/2} & e^{\eta_l/2} \end{pmatrix}, \qquad M_{0,l}^{-1} \begin{pmatrix} 2\sigma_l\cosh\eta_l & -1 \\ 1 & 0 \end{pmatrix} M_{0,l} = \begin{pmatrix} \sigma_l e^{\eta_l} & 0 \\ 0 & \sigma_l e^{-\eta_l} \end{pmatrix} =: R_l.$$

Assembling these blocks (permuted so the coordinates are ordered as $(w_+, w_{e,q}, w_{e,p}, w_-) \in \mathbb{R}^{L_h} \oplus \mathbb{R}^{L_e} \oplus \mathbb{R}^{L_e} \oplus \mathbb{R}^{L_h}$) and premultiplying by $\mathrm{diag}(O, O)$ yields $M_0 \in \mathbb{R}^{2L \times 2L}$ satisfying $M_0^t J M_0 = J_{\mathrm{new}} := \begin{pmatrix} 0 & 0 & -I_{L_h} \\ 0 & J_e & 0 \\ I_{L_h} & 0 & 0 \end{pmatrix}$ (with $J_e = \begin{pmatrix} 0 & -I_{L_e} \\ I_{L_e} & 0 \end{pmatrix}$). Writing $T_0 := \begin{pmatrix} E I_L - \Delta_L & -I_L \\ I_L & 0 \end{pmatrix}$, we have $T(n) = T_0 \begin{pmatrix} I_L & 0 \\ \lambda V(n) & I_L \end{pmatrix}$, so
$$M_0^{-1} T(n) M_0 = R\bigl(I_{2L} - \lambda P(n)\bigr), \qquad R = \mathrm{diag}(R_h^+, R_e, R_h^-),$$
where $R_h^+ = \mathrm{diag}(\sigma_l e^{\eta_l})_{l \in \mathcal{H}}$, $R_h^- = (R_h^+)^{-1}$, $R_e \in \mathrm{O}(2L_e) \cap \mathrm{Sp}(2L_e)$, and
$$P(n) := M_0^{-1} \begin{pmatrix} 0 & 0 \\ -V(n) & 0 \end{pmatrix} M_0 = -B\, O^t V(n) O\, A,$$
with $A \in \mathbb{R}^{L \times 2L}$ the top $L$ rows of $M_0$ and $B \in \mathbb{R}^{2L \times L}$ the right $L$ columns of $M_0^{-1}$. Since all distribution assumptions in Theorems 1–4 (centered, unit variance, $|V| \le M$, $\mathbb{E}[V^3] = 0$, $\mathbb{E}[V^4] = \mu_4$) are invariant under $V \mapsto -V$, replacing $V(n)$ by $-V(n)$ leaves the law of $\Phi_N$ and all Lyapunov exponents unchanged; we therefore write $M_0^{-1} T(n) M_0 = R(I_{2L} + \lambda P(n))$ with the same $P(n) = -B\, O^t V(n) O\, A$ throughout Sections 2–5. Direct inspection of the $2 \times 2$ blocks shows:
1. $A A^t = \mathrm{diag}(b_0, \dots, b_{L-1})$ and $B^t B = \mathrm{diag}(b_0, \dots, b_{L-1})$.
2. Therefore $\|A\| = \|B\| = \sqrt{\kappa}$ and $\|P(n)\| \le \kappa \|V(n)\|_\infty$ for every realization.
3. Because every non-simple channel has $b_l = b_{L-l}$ and $e_{l,c}(m)^2 + e_{l,s}(m)^2 = 2/L$ for every $m$, the diagonal entries $(O B^t B O^t)_{mm} = \frac{1}{L}\sum_{l=0}^{L-1} b_l = \bar b$ are independent of $m$. Since $\mathbb{E}[V_{n,m} V_{n,r}] = \delta_{mr}$,
   $$\mathbb{E}\bigl[P(n)^t P(n)\bigr] = A^t O^t \mathbb{E}\bigl[V(n) O B^t B O^t V(n)\bigr] O A = \bar b\, A^t A.$$
4. When $L_h = 0$ (all channels elliptic), $P(n) = \begin{pmatrix} 0 & 0 \\ -W_n & 0 \end{pmatrix}$ with $W_n := H O^t V(n) O H \in \mathrm{Sym}(L, \mathbb{R})$, $H = \mathrm{diag}(h_0, \dots, h_{L-1})$, so $P(n)^2 = 0$, $\|P(n)\| = \|W_n\|$, and $\mathbb{E}[\|W_n\|_F^2] = \mathbb{E}[\operatorname{tr}(W_n^2)] = \bar b \operatorname{tr}(H^2) = L (h_{\mathrm{av}}^2)^2$ where $h_{\mathrm{av}}^2 = \bar b = S_{\mathcal{E}}/L$.

(All identities above are checked numerically to $< 10^{-13}$ in `verify.py`.)

---

## 2. Theorem 1: Universal All-$\lambda$ Lyapunov-Sum Upper Bound

**Theorem 1.** *Let $L \ge 3$, let $E \in \mathbb{R}$ satisfy $|\mu_l| \ne 2$ for all $l \in \{0, \dots, L-1\}$, let $\lambda > 0$, and let $(V_{n,m})$ be i.i.d. real random variables with $\mathbb{E}[V_{n,m}] = 0$ and $\mathbb{E}[V_{n,m}^2] = 1$. Then*
$$\sum_{p=1}^L \gamma_p(L, E, \lambda) \le \sum_{l \in \mathcal{H}} \eta_l + \frac{L}{2}\log\!\bigl(1 + \lambda^2 \bar b^2\bigr).$$
*In particular, whenever $\mathcal{H} = \emptyset$ (e.g., $L$ odd and $0 < |E| < 4\sin^2(\pi/(2L))$), for every $\lambda > 0$,*
$$\gamma_L(L, E, \lambda) \le \frac{1}{2}\log\!\bigl(1 + \lambda^2 \bar b^2\bigr) \qquad \text{and} \qquad \ell_L(E, \lambda) := \gamma_L(L, E, \lambda)^{-1} \ge \frac{2}{\log(1 + \lambda^2 \bar b^2)}.$$

*Proof.* Let $u_0 \in \mathbb{R}^{2L \times L}$ be a random orthonormal frame drawn from Haar measure on the Stiefel manifold (or the symplectic frame manifold $\mathcal{F}_L$), independent of $(V_{n,m})$. Define inductively $u_n \in \mathbb{R}^{2L \times L}$ with $u_n^t u_n = I_L$ by QR orthonormalization of $R(I_{2L} + \lambda P(n)) u_{n-1}$, with positive-diagonal upper-triangular factor $\mathcal{R}_n$. Then $\|\Lambda^L(M_0^{-1} \Phi_N M_0 u_0)\| = \prod_{n=1}^N \det \mathcal{R}_n$, so
$$\frac{1}{N}\log\|\Lambda^L(M_0^{-1} \Phi_N M_0 u_0)\| = \frac{1}{2N}\sum_{n=1}^N \log\det\!\Bigl(u_{n-1}^t (I_{2L} + \lambda P(n))^t R^t R (I_{2L} + \lambda P(n)) u_{n-1}\Bigr).$$
Note that $D_R := R^t R$ is diagonal with positive entries $\{e^{2\eta_l}\}_{l \in \mathcal{H}}$, $\{1\}_{2L_e \text{ times}}$, and $\{e^{-2\eta_l}\}_{l \in \mathcal{H}}$. For any $X \in \mathbb{R}^{2L \times L}$ of full column rank, setting $U = X(X^t X)^{-1/2}$ ($U^t U = I_L$), the Cauchy–Binet formula gives
$$\frac{\det(X^t D_R X)}{\det(X^t X)} = \det(U^t D_R U) = \sum_{|S| = L} \Bigl(\prod_{i \in S} (D_R)_{ii}\Bigr) (\det U_S)^2 \le \Bigl(\prod_{j=1}^L d_j^\downarrow\Bigr) \sum_{|S|=L} (\det U_S)^2 = \prod_{j=1}^L d_j^\downarrow,$$
where $d_1^\downarrow \ge \dots \ge d_{2L}^\downarrow$ are the sorted diagonal entries of $D_R$. Since $L_h \le L$ and $e^{2\eta_l} > 1 > e^{-2\eta_l}$ for $l \in \mathcal{H}$, we have $\prod_{j=1}^L d_j^\downarrow = \exp\bigl(2\sum_{l \in \mathcal{H}} \eta_l\bigr)$. Applying this to $X = (I_{2L} + \lambda P(n)) u_{n-1}$, then AM–GM on the $L$ positive eigenvalues of $X^t X$, and finally Jensen's inequality (conditioning on $u_{n-1}$, which is independent of $P(n)$):
$$\frac{1}{2}\mathbb{E}\bigl[\log\det(X^t D_R X) \mid u_{n-1}\bigr] \le \sum_{l \in \mathcal{H}} \eta_l + \frac{L}{2}\log\!\left(\frac{1}{L}\mathbb{E}\bigl[\operatorname{tr}(X^t X) \mid u_{n-1}\bigr]\right).$$
Since $\mathbb{E}[P(n)] = 0$, $\mathbb{E}[P(n)^t P(n)] = \bar b A^t A$, and $u_{n-1} u_{n-1}^t \preceq I_{2L}$,
$$\mathbb{E}\bigl[\operatorname{tr}(X^t X) \mid u_{n-1}\bigr] = L + \lambda^2 \bar b \operatorname{tr}(A u_{n-1} u_{n-1}^t A^t) \le L + \lambda^2 \bar b \operatorname{tr}(A A^t) = L(1 + \lambda^2 \bar b^2).$$
Averaging over $n = 1, \dots, N$ yields $\mathbb{E}[X_N] \le \sum_{l\in\mathcal{H}}\eta_l + \frac{L}{2}\log(1 + \lambda^2 \bar b^2)$, where $X_N := \frac{1}{N}\log\|\Lambda^L(M_0^{-1}\Phi_N M_0 u_0)\|$. Because $P(n)^2 = 0$ identically (even when $L_h > 0$), $(I_{2L} + \lambda P(n))^{-1} = I_{2L} - \lambda P(n)$ has norm at most $1 + \lambda\|P(n)\|$, while the diagonal entries of $D_R = R^t R$ satisfy $e^{-2\sum_{l\in\mathcal{H}}\eta_l} \le \prod_{i\in S} (D_R)_{ii} \le e^{2\sum_{l\in\mathcal{H}}\eta_l}$ for every $L$-subset $S$. Hence $|X_N| \le Y_N := \sum_{l\in\mathcal{H}}\eta_l + \frac{L}{N}\sum_{n=1}^N \log(1 + \lambda\|P(n)\|)$, so $X_N + Y_N \ge 0$. Since $\mathbb{E}[\|P(n)\|] \le \kappa\sqrt{L} < \infty$ (from $\mathbb{E}[V^2] = 1$), the strong law of large numbers gives $Y_N \to Y := \sum_{l\in\mathcal{H}}\eta_l + L\,\mathbb{E}[\log(1+\lambda\|P(1)\|)]$ a.s. with $\mathbb{E}[Y_N] = Y < \infty$. By Oseledets' theorem and Fubini's theorem, for a.e. $(\omega, u_0)$ the $L$-plane $\operatorname{span}(u_0)$ is transversal to the bottom $L$-dimensional Oseledets subspace of $\Phi_N(\omega)$, so $X_N \to \sum_{p=1}^L \gamma_p(L, E, \lambda)$ a.s. Applying Fatou's lemma to $X_N + Y_N \ge 0$ gives
$$\sum_{p=1}^L \gamma_p(L, E, \lambda) + Y = \mathbb{E}\bigl[\liminf_{N\to\infty}(X_N + Y_N)\bigr] \le \liminf_{N\to\infty}\mathbb{E}[X_N] + Y,$$
whence $\sum_{p=1}^L \gamma_p(L, E, \lambda) \le \liminf_{N\to\infty}\mathbb{E}[X_N] \le \sum_{l\in\mathcal{H}}\eta_l + \frac{L}{2}\log(1 + \lambda^2 \bar b^2)$. When $\mathcal{H} = \emptyset$, $\gamma_L \le \frac{1}{L}\sum_{p=1}^L \gamma_p$ completes the proof. $\square$

*(Remark: Because $\log(1 + \lambda^2 \bar b^2) \le \lambda^2 \bar b^2$, Theorem 1 gives a factor-of-$4$ envelope above the weak-disorder limit $\frac{L}{8}\lambda^2 (h_{\mathrm{av}}^2)^2$ in Theorem 3 while remaining valid for all $\lambda > 0$ and capturing the $\log\lambda$ strong-disorder scaling.)*

---

## 3. Theorem 2: Exact Deterministic Symplectic Hyperbolic–Elliptic Reduction

**Theorem 2.** *Let $L \ge 3$ and $E \in \mathbb{R}$ satisfy $|\mu_l| \ne 2$ for all $l$ with both $L_h = |\mathcal{H}| \ge 1$ and $L_e = |\mathcal{E}| \ge 1$. Assume $|V_{n,m}| \le M$ deterministically for all $n, m$ (e.g., $M = \sqrt{3}$ for $\mathrm{Unif}[-\sqrt{3}, \sqrt{3}]$). Set $\eta_{\min}^h := \min_{l \in \mathcal{H}} \eta_l > 0$, $\alpha := e^{-\eta_{\min}^h} \in (0, 1)$, and $q := \lambda \kappa M$. If*
$$0 < \lambda \le \lambda_{\mathrm{sep}}(L, E, M) := \frac{1 - \alpha}{6 \kappa M},$$
*let $r_* := \frac{2\alpha q}{1 - \alpha - (1+\alpha)q + \sqrt{(1 - \alpha - (1+\alpha)q)^2 - 4\alpha q^2}}$ (which satisfies $0 < r_* \le \frac{3\alpha q}{1-\alpha} \le \frac{\alpha}{2} < \frac{1}{2}$). Starting from $Z_0 = (Z_{e,0}, Z_{-,0}) = (0, 0) \in \mathbb{R}^{(2L_e + L_h) \times L_h}$, define inductively for $n \ge 0$, writing $R_{n+1} := M_0^{-1} T(n+1) M_0$ in the $(+, e, -)$ block decomposition:*
$$\begin{pmatrix} A_{++}(n+1) \\ Y_{e,n+1} \\ Y_{-,n+1} \end{pmatrix} := R_{n+1} \begin{pmatrix} I_{L_h} \\ Z_{e,n} \\ Z_{-,n} \end{pmatrix}, \qquad Z_{e,n+1} := Y_{e,n+1} A_{++}(n+1)^{-1}, \qquad Z_{-,n+1} := Y_{-,n+1} A_{++}(n+1)^{-1}.$$
*Then for every $n \ge 0$:*
1. *$A_{++}(n+1)$ is invertible with $\sigma_{\min}(A_{++}(n+1)) \ge \beta_+ := \alpha^{-1}(1 - q(1+r_*)) \ge \alpha^{-1}(1 - \frac{3}{2}q)$, and $\|Z_n\| \le r_*$.*
2. *The matrix*
   $$K_n := \begin{pmatrix} I_{L_h} & 0 & 0 \\ Z_{e,n} & I_{2L_e} & 0 \\ Z_{-,n} & Z_{e,n}^t J_e & I_{L_h} \end{pmatrix}$$
   *lies in $\mathrm{Sp}(2L, \mathbb{R})$ (i.e., $K_n^t J_{\mathrm{new}} K_n = J_{\mathrm{new}}$), satisfies $\|K_n\|, \|K_n^{-1}\| \le C(r_*)$ uniformly in $n$, and block-upper-triangularizes $R_{n+1}$:*
   $$K_{n+1}^{-1} R_{n+1} K_n = \begin{pmatrix} A_{++}(n+1) & A_{+e}(n+1) & A_{+-}(n+1) \\ 0 & \widetilde{T}(n+1) & A_{e-}(n+1) \\ 0 & 0 & (A_{++}(n+1)^{-1})^t \end{pmatrix},$$
   *where $\widetilde{T}(n+1) \in \mathrm{Sp}(2L_e, \mathbb{R})$ satisfies $\|\widetilde{T}(n+1)\| = \|\widetilde{T}(n+1)^{-1}\| \le \beta_e := 1 + q(1 + \alpha^{-1} r_*)(1 + r_*) \le 1 + \frac{9}{4}q$, with strict dominated-splitting gap*
   $$\beta_+ - \beta_e \ge \frac{3}{8}\bigl(\alpha^{-1} - 1\bigr) > 0.$$
3. *Almost surely (in fact, for every realization satisfying $|V_{n,m}| \le M$),*
   $$\sum_{p=1}^{L_h} \gamma_p(L, E, \lambda) = \lim_{N\to\infty} \frac{1}{N} \log\bigl|\det\bigl(A_{++}(N)\cdots A_{++}(1)\bigr)\bigr|$$
   *and the $L_e$ smallest non-negative Lyapunov exponents equal those of the reduced elliptic cocycle $\widetilde{\Phi}_N := \widetilde{T}(N)\cdots \widetilde{T}(1) \in \mathrm{Sp}(2L_e, \mathbb{R})$:*
   $$\gamma_{L_h + j}(L, E, \lambda) = \gamma_j(\widetilde{\Phi}) \qquad (j = 1, \dots, L_e).$$

*Proof.* Write $Z_n = \binom{Z_{e,n}}{Z_{-,n}}$ and $R_{n+1} = \mathrm{diag}(R_h^+, R_\perp)(I_{2L} + \lambda P(n+1))$ with $R_\perp = \mathrm{diag}(R_e, R_h^-)$. We have $\|(R_h^+)^{-1}\| = \alpha$, $\|R_\perp\| = \max(1, \alpha) = 1$, and $\|\lambda P(n+1)\| \le q$.

*(1) Invariant cone.* Assume $\|Z_n\| \le r_*$. First check $r_*$: since $q \le \frac{1-\alpha}{6}$, we have $1 - \alpha - (1+\alpha)q \ge \frac{2}{3}(1-\alpha) > 0$ and $(1 - \alpha - (1+\alpha)q)^2 - 4\alpha q^2 \ge \frac{4}{9}(1-\alpha)^2 - \frac{\alpha}{9}(1-\alpha)^2 = \frac{4-\alpha}{9}(1-\alpha)^2 > 0$. Hence $r_* \in (0, 1)$ is real and solves the quadratic $q r_*^2 - (1 - \alpha - (1+\alpha)q) r_* + \alpha q = 0$, equivalently $\alpha \frac{q + (1+q)r_*}{1 - q(1+r_*)} = r_*$, and satisfies $r_* \le \frac{2\alpha q}{\frac{2}{3}(1-\alpha)} = \frac{3\alpha q}{1-\alpha} \le \frac{\alpha}{2} < \frac{1}{2}$. Now
$$A_{++}(n+1) = R_h^+\bigl(I_{L_h} + \lambda P_{++} + \lambda P_{+\perp} Z_n\bigr), \qquad \|\lambda P_{++} + \lambda P_{+\perp} Z_n\| \le q\sqrt{1 + r_*^2} \le q(1 + r_*) \le \frac{3}{2}q \le \frac{1}{4} < 1.$$
Thus $A_{++}(n+1)$ is invertible with $\|A_{++}(n+1)^{-1}\| \le \alpha / (1 - q(1+r_*)) = \beta_+^{-1}$. Moreover,
$$Z_{n+1} = R_\perp \bigl(\lambda P_{\perp +} + (I_\perp + \lambda P_{\perp\perp}) Z_n\bigr)\bigl(I_{L_h} + \lambda P_{++} + \lambda P_{+\perp} Z_n\bigr)^{-1} (R_h^+)^{-1},$$
so $\|Z_{n+1}\| \le \alpha \frac{q + (1+q)r_*}{1 - q(1+r_*)} = r_*$. By induction from $Z_0 = 0$, $\|Z_n\| \le r_*$ for all $n \ge 0$.

*(2) Symplectic block upper triangularization.* Let $W_+(n) := \operatorname{span}\binom{I_{L_h}}{Z_n}$. For $n = 0$, $W_+(0) = E_h^+$ is isotropic ($Z_{-,0} - Z_{-,0}^t = 0 = Z_{e,0}^t J_e Z_{e,0}$). Since $R_{n+1} \in \mathrm{Sp}(2L, \mathbb{R})$ maps $W_+(n)$ onto $W_+(n+1)$, induction ensures $W_+(n)$ is isotropic for all $n \ge 0$, which reads $Z_{-,n} - Z_{-,n}^t = Z_{e,n}^t J_e Z_{e,n}$. Setting $\varphi_n := Z_{e,n}^t J_e$, direct multiplication verifies
$$K_n^t J_{\mathrm{new}} K_n = \begin{pmatrix} Z_{-,n}^t - Z_{-,n} + Z_{e,n}^t J_e Z_{e,n} & Z_{e,n}^t J_e - \varphi_n & -I_{L_h} \\ J_e Z_{e,n} + \varphi_n^t & J_e & 0 \\ I_{L_h} & 0 & 0 \end{pmatrix} = J_{\mathrm{new}}$$
(using $J_e^t = -J_e$). Because $K_n$ is unit block lower triangular with $\|Z_{e,n}\|, \|Z_{-,n}\|, \|\varphi_n\| \le r_* < 1/2$, both $\|K_n\|$ and $\|K_n^{-1}\|$ are uniformly bounded by a constant $C(r_*)$. The first $L_h$ columns of $K_n$ span $W_+(n)$ and the first $L_h + 2L_e$ columns span $W_+(n)^{\perp_{J_{\mathrm{new}}}}$. Since $R_{n+1}$ preserves both subspaces, $B_{n+1} := K_{n+1}^{-1} R_{n+1} K_n$ is block upper triangular and belongs to $\mathrm{Sp}(2L, \mathbb{R})$. Symplecticity forces $\widetilde{T}(n+1) \in \mathrm{Sp}(2L_e, \mathbb{R})$ (hence $\|\widetilde{T}(n+1)^{-1}\| = \|-J_e \widetilde{T}(n+1)^t J_e\| = \|\widetilde{T}(n+1)\|$) and the $(3,3)$ block to equal $(A_{++}(n+1)^{-1})^t$. Computing the $(2,2)$ block explicitly gives
$$\widetilde{T}(n+1) = R_e\Bigl(I_{2L_e} + \lambda P_{ee} + \lambda P_{e-}\varphi_n - Z'_{e,n+1}\bigl(\lambda P_{+e} + \lambda P_{+-}\varphi_n\bigr)\Bigr),$$
where $Z'_{e,n+1} := R_e^{-1} Z_{e,n+1} R_h^+$ satisfies $\|Z'_{e,n+1}\| \le \frac{q + (1+q)r_*}{1 - q(1+r_*)} = \alpha^{-1} r_*$ (avoiding any dependence on $\eta_{\max}^h$). Using $\|\varphi_n\| \le r_*$ and $\alpha^{-1} r_* \le \frac{3q}{1-\alpha} \le \frac{1}{2}$,
$$\|\widetilde{T}(n+1)\| \le 1 + q(1 + \alpha^{-1} r_*)(1 + r_*) \le 1 + q\cdot\frac{3}{2}\cdot\frac{3}{2} = 1 + \frac{9}{4}q.$$
Therefore $\alpha(\beta_+ - \beta_e) \ge (1 - \frac{3}{2}q) - \alpha(1 + \frac{9}{4}q) = (1 - \alpha) - (\frac{3}{2} + \frac{9}{4}\alpha)q > (1 - \alpha) - \frac{15}{4}q \ge \frac{3}{8}(1 - \alpha)$, giving $\beta_+ - \beta_e \ge \frac{3}{8}(\alpha^{-1} - 1) > 0$.

*(3) Exact decoupling of Lyapunov exponents.* Set $\rho := \beta_e / \beta_+ < 1$. All off-diagonal blocks $A_{+e}(n+1), A_{+-}(n+1), A_{e-}(n+1)$ are uniformly bounded in $n$ since $\|K_n\|, \|K_n^{-1}\| \le C(r_*)$ and $\|R_{n+1}\| \le e^{\eta_{\max}^h}(1+q)$. On $\ell^\infty(\mathbb{Z}_{\ge 0})$, the three affine operators
$$(\mathcal{T}_X X)_n := A_{++}(n+1)^{-1}\bigl(X_{n+1}\widetilde{T}(n+1) - A_{+e}(n+1)\bigr),$$
$$(\mathcal{T}_U U)_n := \widetilde{T}(n+1)^{-1}\bigl(U_{n+1} A_{--}(n+1) - A_{e-}(n+1)\bigr),$$
$$(\mathcal{T}_Y Y)_n := A_{++}(n+1)^{-1}\bigl(Y_{n+1} A_{--}(n+1) - A_{+e}(n+1) U_n - A_{+-}(n+1)\bigr)$$
have Lipschitz constants at most $\rho$, $\rho$, and $\beta_+^{-2} \le \rho^2$, respectively (as $\|A_{--}(n+1)\| = \|A_{++}(n+1)^{-1}\| \le \beta_+^{-1}$ and $\beta_e \ge 1$). By the Banach fixed-point theorem, they admit unique bounded solutions $(X_n), (U_n), (Y_n)$ in $\ell^\infty(\mathbb{Z}_{\ge 0})$. The unit block-upper-triangular matrices
$$S_n := \begin{pmatrix} I_{L_h} & X_n & Y_n \\ 0 & I_{2L_e} & U_n \\ 0 & 0 & I_{L_h} \end{pmatrix}$$
satisfy $\sup_{n \ge 0} \max(\|S_n\|, \|S_n^{-1}\|) < \infty$ and $S_{n+1}^{-1} B_{n+1} S_n = \mathrm{diag}(A_{++}(n+1), \widetilde{T}(n+1), A_{--}(n+1))$. Consequently,
$$\Phi_N = (M_0 K_N S_N)\,\mathrm{diag}\bigl(\mathbf{A}_N,\, \widetilde{\Phi}_N,\, \mathbf{F}_N\bigr)\,(M_0 K_0 S_0)^{-1},$$
where $\mathbf{A}_N = A_{++}(N)\cdots A_{++}(1)$ and $\mathbf{F}_N = A_{--}(N)\cdots A_{--}(1)$. Since $\sigma_{\min}(\mathbf{A}_N) \ge \beta_+^N > \beta_e^N \ge \sigma_1(\widetilde{\Phi}_N) \ge \dots \ge \sigma_{2L_e}(\widetilde{\Phi}_N) \ge \beta_e^{-N} > \beta_+^{-N} \ge \sigma_{\max}(\mathbf{F}_N)$ and $\|M_0 K_N S_N\|, \|(M_0 K_0 S_0)^{-1}\|$ are bounded uniformly in $N$, the singular values of $\Phi_N$ coincide up to a constant multiplicative factor independent of $N$ with the sorted singular values of the three blocks. Taking $\frac{1}{N}\log$ and letting $N \to \infty$ gives the exact identities (noting $\prod_{p=1}^{L_h} \sigma_p(\mathbf{A}_N) = |\det \mathbf{A}_N|$). $\square$

Certified numerical values of $\lambda_{\mathrm{sep}}(L, 3/4, \sqrt{3})$ and $\beta_+ - \beta_e$ for $L = 5, 8, 12, 16$ are tabulated in Section 6.

---

## 4. Unitary Representation and Theorem 3: Explicit $\mathcal{O}(\lambda^4)$ Lyapunov-Sum Expansion

Assume now that all channels are elliptic ($L_h = 0$, $L_e = L$). For any symplectic frame $u = \binom{X}{Y} \in \mathcal{F}_L$ ($X, Y \in \mathbb{R}^{L\times L}$ with $X^t X + Y^t Y = I_L$ and $X^t Y = Y^t X$), the matrix $U := X + i Y$ lies in $\mathrm{U}(L)$, and $S := \bar U U^* = (X X^t - Y Y^t) - 2i X Y^t$ is unitary and complex symmetric ($S^t = S$, $S^* S = I_L$). Let $D := \mathrm{diag}(e^{i\eta_0}, \dots, e^{i\eta_{L-1}})$ and $W_n := H O^t V(n) O H \in \mathrm{Sym}(L, \mathbb{R})$.

Under $R(I_{2L} + \lambda P(n)) \binom{X_{n-1}}{Y_{n-1}} = R\binom{X_{n-1}}{Y_{n-1} - \lambda W_n X_{n-1}}$, the complex frame transforms by
$$U'_n = M_n U_{n-1}, \qquad M_n := D(I_L - Z_n), \qquad Z_n := \frac{i\lambda}{2} W_n (I_L + S_{n-1}).$$
Here $\|Z_n\| \le \lambda \|W_n\| =: t_n$. Gram–Schmidt orthonormalization gives $U_n = U'_n \mathcal{R}_n^{-1}$ with real upper-triangular $\mathcal{R}_n$ satisfying $\mathcal{R}_n^t \mathcal{R}_n = U_{n-1}^*(M_n^* M_n) U_{n-1}$, and
$$M_n^* M_n = I_L + \lambda A_n + \lambda^2 B_n =: I_L + \Delta_n, \qquad A_n := \frac{i}{2}(S_{n-1}^* W_n - W_n S_{n-1}), \qquad B_n := \frac{1}{4}(I_L + S_{n-1}^*) W_n^2 (I_L + S_{n-1}).$$
Note $\|A_n\| \le \|W_n\|$ and $\|B_n\| \le \|W_n\|^2$, so $\|\Delta_n\| \le 2t_n + t_n^2$. Since $I_{2L} + \lambda P(n)$ and its inverse $I_{2L} - \lambda P(n)$ both have operator norm at most $1 + t_n$, every eigenvalue of $\mathcal{R}_n^t \mathcal{R}_n$ lies in $[(1+t_n)^{-2}, (1+t_n)^2]$ deterministically for every $\lambda > 0$ and every $W_n$.

**Recursion for $S_n$.** Using $\overline{U'_n} = D^*(S_{n-1} + Z_n) U_{n-1}$ (since $S_{n-1}^* S_{n-1} = I_L$ implies $(I_L + S_{n-1}^*) S_{n-1} = I_L + S_{n-1}$) and $U_n = U'_n \mathcal{R}_n^{-1}$ with real $\mathcal{R}_n$,
$$S_n = \overline{U'_n} (U'^*_n U'_n)^{-1} U'^*_n = D^* (S_{n-1} + Z_n)(I_L - Z_n)^{-1} D^* = D^* S_{n-1} D^* + D^*(I_L + S_{n-1}) Z_n (I_L - Z_n)^{-1} D^*.$$
Writing $S_n = D^* S_{n-1} D^* + i\lambda D^* \cdot \frac{1}{2}(I_L + S_{n-1}) W_n (I_L + S_{n-1}) D^* + R_{1,n}$, the exact identity $R_{1,n} = D^*(I_L + S_{n-1}) Z_n^2 (I_L - Z_n)^{-1} D^*$ and unitarity $\|S_n\| = \|D^* S_{n-1} D^*\| = 1$ give, for **all** $\lambda > 0$ and all $W_n$:
- If $t_n \le 1/2$: $\|S_n - D^* S_{n-1} D^*\| \le 4 t_n$ and $\|R_{1,n}\| \le 4 t_n^2$.
- If $t_n > 1/2$: $\|S_n - D^* S_{n-1} D^*\| \le 2 \le 4 t_n$ and $\|R_{1,n}\| \le 2 + 2 t_n \le 12 t_n^2$ (since $12 t^2 - 2t - 2 = 2(3t+1)(2t-1) \ge 0$ for $t \ge 1/2$).

Hence unconditionally $\|S_n - D^* S_{n-1} D^*\| \le 4 t_n$ and $\|R_{1,n}\| \le 12 t_n^2$.

**Complex DFT transformation.** Let $F \in \mathrm{U}(L)$ be the unitary DFT, $F_{mr} = L^{-1/2} e^{2\pi i m r/L}$, so $O = F U_{FO}$ for a unitary $U_{FO}$ satisfying $\overline{U_{FO}} = J_f U_{FO}$ where $(J_f)_{jk} = \delta_{j, -k \bmod L}$. Setting $U_{c,n} := U_{FO} U_n$, $v_{c,n} := U_{c,n} e_L$, and $S_{c,n} := U_{FO} S_n U_{FO}^* = J_f \overline{U_{c,n}} U_{c,n}^*$, we have $|S_{c,n,kl}| \le 1$, $S_{c,n} = D_c^* S_{c,n-1} D_c^* + i\lambda D_c^* X_{c,n} D_c^* + R_{1,c,n}$ with the exact same norm bounds $4 t_n$ and $12 t_n^2$, and in the complex DFT basis $W_{c,n} = H_c F^* V(n) F H_c$ satisfies
$$\mathbb{E}\bigl[W_{c,n,jk} W_{c,n,lm}\bigr] = \frac{1}{L} h_j h_k h_l h_m\, \delta_{j + l \equiv k + m \pmod L}.$$

**Moment parameters.** Set $M_2 := \mathbb{E}[\|W_n\|^2]$ and $M_4 := \mathbb{E}[\|W_n\|^4]$.
- For any bounded law $|V_{n,m}| \le M$ (e.g., $\mathrm{Unif}[-\sqrt{3}, \sqrt{3}]$ with $M = \sqrt{3}$), $\|W_n\| \le h_{\max}^2 M$ deterministically, so $M_2 \le h_{\max}^4 M^2$ and $M_4 \le h_{\max}^8 M^4$.
- For any law with $\mathbb{E}[V] = 0$, $\mathbb{E}[V^2] = 1$, $\mathbb{E}[V^4] = \mu_4 < \infty$ (e.g., $\mathcal{N}(0,1)$ with $\mu_4 = 3$), using $\|W_n\| \le \|W_n\|_F$ and $K_{mr} := (O H^2 O^t)_{mr}^2$ (so $K_{mm} = (h_{\mathrm{av}}^2)^2$ and $\sum_r K_{mr} = h_{\mathrm{av}}^4$):
  $$M_2 \le \mathbb{E}[\|W_n\|_F^2] = L (h_{\mathrm{av}}^2)^2, \qquad M_4 \le \mathbb{E}[\|W_n\|_F^4] = (\mu_4 + L - 1)L(h_{\mathrm{av}}^2)^4 + 2\sum_{m\ne r} K_{mr}^2 \le L\bigl((\mu_4 + L - 1)(h_{\mathrm{av}}^2)^4 + 2(h_{\mathrm{av}}^4)^2\bigr).$$

**Telescoping product lemma.** Let $(a_1, \dots, a_m)$ be $\mathcal{F}_{n-1}$-measurable complex random variables and $(a'_1, \dots, a'_m)$ be $\mathcal{F}_n$-measurable, all of modulus $\le 1$. Suppose $a'_k - a_k = \xi_k + r_k$ with $\mathbb{E}[\xi_k \mid \mathcal{F}_{n-1}] = 0$, $|a'_k - a_k| \le c_k t_n$, and $|r_k| \le d_k t_n^2$ for all $k$. Then
$$\Bigl|\mathbb{E}\Bigl[\prod_{k=1}^m a'_k - \prod_{k=1}^m a_k\Bigr]\Bigr| \le \Bigl(\sum_{k=1}^m d_k + \sum_{1 \le i < k \le m} c_i c_k\Bigr) \lambda^2 M_2.$$
*Proof.* Write $\prod_{k=1}^m a'_k - \prod_{k=1}^m a_k = \sum_{k=1}^m (\prod_{i<k} a_i)(a'_k - a_k)(\prod_{j>k} a_j) + \sum_{k=2}^m (\prod_{i<k} a'_i - \prod_{i<k} a_i)(a'_k - a_k)(\prod_{j>k} a_j)$. In the first sum, $\xi_k$ has zero conditional expectation given $\mathcal{F}_{n-1}$, leaving at most $\sum_k d_k \lambda^2 M_2$. In the second sum, $|\prod_{i<k} a'_i - \prod_{i<k} a_i| \le \sum_{i<k} |a'_i - a_i|$ by telescoping with $|a_r|, |a'_r| \le 1$, yielding at most $\sum_{i<k} c_i c_k \lambda^2 M_2$. $\square$

### Theorem 3 (Explicit $\mathcal{O}(\lambda^4)$ Lyapunov-Sum Theorem)

Define the non-resonance gap
$$\delta_{4,+}(L, E) := \min\bigl\{\bigl|1 - e^{-i(\eta_k + \eta_l + \eta_m + \eta_j)}\bigr| : j, k, l, m \in \{0, \dots, L-1\},\; j + l \equiv k + m \pmod L\bigr\}$$
and $Q_4(L, E) := \sum_{j+l \equiv k+m \pmod L} h_j h_k h_l h_m$. Assume $\mathcal{H} = \emptyset$, $\delta_{4,+}(L, E) > 0$, and $\mathbb{E}[V] = \mathbb{E}[V^3] = 0$, $\mathbb{E}[V^2] = 1$, $\mathbb{E}[V^4] = \mu_4 < \infty$. Let
$$C_{\mathcal{E}}(L, E; C_{\mathrm{tay}}, M_2, M_4) := C_{\mathrm{tay}}\, L M_4 + \frac{3}{2} L M_2 h_{\mathrm{av}}^2 h_{\mathrm{av}}^4 + \frac{5 M_2}{L\,\delta_{4,+}(L, E)} Q_4(L, E).$$

**Theorem 3.** *Under the above hypotheses:*
1. *(Unbounded or general $\lambda > 0$.) With $C_{\mathrm{tay}} = C_{\mathrm{tay}}^{\mathrm{all}} := \frac{540741}{2500}$, for every $\lambda > 0$,*
   $$\left|\sum_{p=1}^L \gamma_p(L, E, \lambda) - \frac{\lambda^2}{8L} S_{\mathcal{E}}^2\right| \le C_{\mathcal{E}}\bigl(L, E; C_{\mathrm{tay}}^{\mathrm{all}}, M_2, M_4\bigr)\,\lambda^4.$$
2. *(Bounded disorder $|V_{n,m}| \le M$.) With $C_{\mathrm{tay}} = C_{\mathrm{tay}}^{\mathrm{in}} := \frac{12587}{1875}$, the same bound holds for every $0 < \lambda \le \frac{1}{5 h_{\max}^2 M}$ with $M_2 = h_{\max}^4 M^2$ and $M_4 = h_{\max}^8 M^4$.*

*Proof.* Drawing $u_0 \sim \mathrm{Haar}(\mathcal{F}_L)$ independently of $(V_{n,m})$, we have $\sum_{p=1}^L \gamma_p = \lim_{N\to\infty} \frac{1}{2N}\sum_{n=1}^N \mathbb{E}[\log\det(I_L + \Delta_n)]$. Define the homogeneous polynomials in $V(n)$:
$$Q_{1,n} := \lambda \operatorname{tr}(A_n), \qquad Q_{2,n} := \lambda^2\Bigl(\operatorname{tr}(B_n) - \frac{1}{2}\operatorname{tr}(A_n^2)\Bigr), \qquad Q_{3,n} := \lambda^3\Bigl(-\operatorname{tr}(A_n B_n) + \frac{1}{3}\operatorname{tr}(A_n^3)\Bigr).$$
Since $\mathbb{E}[V_{n,m}] = \mathbb{E}[V_{n,m}^3] = 0$ and the entries of $V(n)$ are independent of each other and of $S_{n-1}$, we have $\mathbb{E}[Q_{1,n}] = \mathbb{E}[Q_{3,n}] = 0$ identically.

- On the event $\{t_n \le 1/5\}$, $\|\Delta_n\| \le 2t_n + t_n^2 \le \frac{11}{5} t_n \le \frac{11}{25} < \frac{1}{2}$. Each real eigenvalue $\nu$ of $\Delta_n$ satisfies $|\log(1+\nu) - \nu + \frac{1}{2}\nu^2 - \frac{1}{3}\nu^3| \le \frac{\nu^4}{4(1-|\nu|)} \le \frac{1}{2}\nu^4$, and the remaining degree-$\ge 4$ trace terms are $-\frac{1}{2}\lambda^4\operatorname{tr}(B_n^2) + \lambda^4\operatorname{tr}(A_n^2 B_n) + \lambda^5\operatorname{tr}(A_n B_n^2) + \frac{1}{3}\lambda^6\operatorname{tr}(B_n^3)$ (using cyclicity of trace). Bounding $\operatorname{tr}(X) \le L\|X\|$ with $\|A_n\| \le \|W_n\|$, $\|B_n\| \le \|W_n\|^2$, and $t_n \le 1/5$ yields
  $$\frac{1}{2}\bigl|\log\det(I_L + \Delta_n) - Q_{1,n} - Q_{2,n} - Q_{3,n}\bigr| \le \frac{1}{2}\Bigl(\frac{1}{2} + 1 + \frac{1}{5} + \frac{1}{75} + \frac{1}{2}\Bigl(\frac{11}{5}\Bigr)^4\Bigr) L t_n^4 = \frac{12587}{1875} L t_n^4.$$
  When $|V_{n,m}| \le M$ and $\lambda \le \frac{1}{5 h_{\max}^2 M}$, we have $t_n \le 1/5$ deterministically.
- On $\{t_n > 1/5\}$, we have $|\log\det(M_n^* M_n)| \le 2L\log(1 + t_n) \le 2L t_n$, $|Q_{1,n}| \le L t_n$, $|Q_{2,n}| \le \frac{3}{2} L t_n^2$, and $|Q_{3,n}| \le \frac{4}{3} L t_n^3$. Using $t_n^k \le 5^{4-k} t_n^4$ for $k = 1, 2, 3$ yields
  $$\frac{1}{2}\bigl|\log\det(I_L + \Delta_n) - Q_{1,n} - Q_{2,n} - Q_{3,n}\bigr| \le \frac{1}{2}\Bigl(3\cdot 125 + \frac{3}{2}\cdot 25 + \frac{4}{3}\cdot 5\Bigr) L t_n^4 = \frac{2515}{12} L t_n^4.$$
Adding both bounds gives $\bigl|\frac{1}{2}\mathbb{E}[\log\det(I_L+\Delta_n) - Q_{2,n}]\bigr| \le C_{\mathrm{tay}} L M_4 \lambda^4$ (with $C_{\mathrm{tay}}^{\mathrm{all}} = \frac{12587}{1875} + \frac{2515}{12} = \frac{540741}{2500}$).

Next, expand $\frac{1}{2} Q_{2,n}$ using $S_{n-1}^* S_{n-1} = I_L$:
$$\frac{1}{2} Q_{2,n} = \frac{\lambda^2}{8}\operatorname{tr}\bigl(W_n^2 (I_L + S_{n-1} + S_{n-1}^*)\bigr) + \frac{\lambda^2}{8}\operatorname{Re}\operatorname{tr}(W_n S_{n-1} W_n S_{n-1}).$$
Taking expectation over $V(n)$ gives
$$\frac{1}{2}\mathbb{E}[Q_{2,n} \mid S_{n-1}] = \frac{\lambda^2}{8L} S_{\mathcal{E}}^2 + \frac{\lambda^2}{4} h_{\mathrm{av}}^2 \operatorname{Re}\sum_{j=0}^{L-1} h_j^2 S_{n-1, jj} + \frac{\lambda^2}{8L}\operatorname{Re}\sum_{j+l \equiv k+m \pmod L} h_j h_k h_l h_m\, S_{c,n-1,kl} S_{c,n-1,mj}.$$
For the diagonal term, $|1 - e^{-2i\eta_j}| = 2\sin\eta_j = 2 h_j^{-2}$, and telescoping $S_n - D^* S_{n-1} D^*$ with $\|\mathbb{E}[R_{1,n}\mid S_{n-1}]\| \le 12\lambda^2 M_2$ gives $\bigl|\frac{1}{N}\sum_{n=0}^{N-1} \mathbb{E}[S_{n,jj}]\bigr| \le \frac{1}{N\sin\eta_j} + \frac{6\lambda^2 M_2}{\sin\eta_j}$. Summing yields $\frac{\lambda^2}{4} h_{\mathrm{av}}^2 \sum_j h_j^2 \cdot 6\lambda^2 M_2 h_j^2 = \frac{3}{2} L M_2 h_{\mathrm{av}}^2 h_{\mathrm{av}}^4 \lambda^4$ as $N \to \infty$. For the quartic term, apply the telescoping product lemma with $m = 2$, $c_1 = c_2 = 4$, $d_1 = d_2 = 12$ (giving $2\cdot 12 + 4\cdot 4 = 40$) to $a_1 = S_{c,n-1,kl}$, $a_2 = S_{c,n-1,mj}$ (and $a'_1 = e^{i(\eta_k+\eta_l)} S_{c,n,kl}$, $a'_2 = e^{i(\eta_m+\eta_j)} S_{c,n,mj}$). Dividing by $|1 - e^{-i(\eta_k+\eta_l+\eta_m+\eta_j)}| \ge \delta_{4,+}(L, E)$ gives $\frac{1}{8L} \cdot \frac{40}{\delta_{4,+}} M_2 Q_4 \lambda^4 = \frac{5 M_2}{L\,\delta_{4,+}} Q_4 \lambda^4$ as $N \to \infty$. $\square$

---

## 5. Theorem 4: Refutation and Exact Correction of Schulz-Baldes (2004)

### 5.1 Theorem 4A: Exact Counterexamples to Lemma 1(ii)–(iv) and Lemma 3(ii) of `arXiv:math-ph/0405018`

In `arXiv:math-ph/0405018` (Lemma 1 (`lem-matrixel`), items (ii)–(iv)), it is claimed for all unit vectors $w_l^\tau \in \pi_l^\tau \mathbb{C}^{2L}$ and $w_k^\sigma \in \pi_k^\sigma \mathbb{C}^{2L}$ (with $k \ne l$ or $\sigma \ne \tau$) that for elliptic channels ($g_l = g_k = 1$),
$$\mathbb{E}\bigl[\langle w_l^\tau | P | w_k^\sigma \rangle \langle w_k^\sigma | P | w_l^\tau \rangle\bigr] = -\tau\sigma \frac{1}{4L} h_l^2 h_k^2, \qquad \mathbb{E}\bigl[\langle w_l^\tau | P^* | w_k^\sigma \rangle \langle w_k^\sigma | P | w_l^\tau \rangle\bigr] = \frac{1}{4L} h_l^2 h_k^2,$$
$$\mathbb{E}\bigl[\langle w_l^\sigma | \tilde P | w_k^{-\sigma} \rangle \langle w_k^{-\sigma} | \tilde P | w_l^\sigma \rangle\bigr] = \frac{1}{L} h_l^2 h_k^2.$$
In the proof of Lemma 1(ii), the author expands in plane-wave coefficients $(a_l, b_l)$ and $(a_k, b_k)$ and states: *"With a bit of care, one can now check that the expectation value of the product of the last two factors is equal to 1."* This fails whenever the two channels carry degenerate modes ($\pm l$, $\pm k$ with $1 \le l, k < L/2$) that produce additional momentum-conserving collisions mod $L$.

Specifically, for normalized real-space wavefunctions $\psi_l(m) = L^{-1/2}(a_l e^{2\pi i l m/L} + b_l e^{-2\pi i l m/L})$ and $\psi_k(m) = L^{-1/2}(a_k e^{2\pi i k m/L} + b_k e^{-2\pi i k m/L})$ with $|a_l|^2 + |b_l|^2 = |a_k|^2 + |b_k|^2 = 1$ and $w_l^- = \overline{w_l^+}$, $w_k^- = \overline{w_k^+}$, the true factor replacing $1$ in Lemma 1(ii)–(iv) is
$$F_L(\psi_l, \psi_k) := L\,\mathbb{E}\bigl[|\langle \psi_l, V \psi_k \rangle|^2\bigr] = L \sum_{m=0}^{L-1} |\psi_l(m)|^2 |\psi_k(m)|^2.$$
Evaluating this exact rational sum (verified in `fractions.Fraction` and `flint.acb` in `verify.py`) yields:

| Case | $L$ | $(l, k)$ | $(\psi_l, \psi_k)$ | True $F_L$ | Claimed in `arXiv:math-ph/0405018` |
| --- | --- | --- | --- | --- | --- |
| Degenerate self-coupling | $3$ | $(1, 1)$ | $(\cos, \cos)$ | $3/2$ | $1$ |
| Degenerate self-coupling | $3$ | $(1, 1)$ | $(\cos, \sin)$ | $1/2$ | $1$ |
| Quarter-width Umklapp ($l = L/4$) | $4$ | $(1, 1)$ | $(\cos, \cos)$ | $2$ | $1$ |
| Quarter-width Umklapp ($l = L/4$) | $4$ | $(1, 1)$ | $(\cos, \sin)$ | $0$ | $1$ |
| Half-width Umklapp ($l + k = L/2$) | $6$ | $(1, 2)$ | $(\cos, \cos)$ | $3/2$ | $1$ |
| Half-width Umklapp ($l + k = L/2$) | $6$ | $(1, 2)$ | $(\sin, \cos)$ | $1/2$ | $1$ |
| Half-width Umklapp ($l + k = L/2$) | $8$ | $(1, 3)$ | $(\cos, \cos)$ | $3/2$ | $1$ |
| Half-width Umklapp ($l + k = L/2$) | $8$ | $(1, 3)$ | $(\sin, \cos)$ | $1/2$ | $1$ |

For $l = k$ with $1 \le l < L/2$ and a single vector $u_p$ ($\psi_k = \psi_l$, writing $z_l^+ = a_l$, $z_l^- = b_l$, $\rho_{p,l} = |z_l^+|^2 + |z_l^-|^2$):
- If $4l \not\equiv 0 \pmod L$: $L\sum_m |\psi_l(m)|^4 = \rho_{p,l}^2 + 2|z_l^+|^2|z_l^-|^2$ (attaining $\frac{3}{2}\rho_{p,l}^2$ for standing waves $|z_l^+| = |z_l^-|$).
- If $4l \equiv 0 \pmod L$ (i.e., $4 \mid L$ and $l = L/4$): $L\sum_m |\psi_l(m)|^4 = \rho_{p,l}^2 + 2|z_l^+|^2|z_l^-|^2 + 2\operatorname{Re}((z_l^+)^2 (\overline{z_l^-})^2) = \rho_{p,l}^2 + 4(\operatorname{Re}(z_l^+ \overline{z_l^-}))^2 \in [\rho_{p,l}^2, 2\rho_{p,l}^2]$.

For $L$ even and $1 \le l < k < L/2$ with $l + k = L/2$ (note $2k \equiv -2l \pmod L$):
$$L\sum_{m=0}^{L-1} |\psi_l(m)|^2 |\psi_k(m)|^2 = \rho_{p,l}\rho_{p,k} + 2\operatorname{Re}\bigl(z_l^+ \overline{z_l^-} z_k^+ \overline{z_k^-}\bigr) \in \bigl[\tfrac{1}{2}\rho_{p,l}\rho_{p,k},\; \tfrac{3}{2}\rho_{p,l}\rho_{p,k}\bigr].$$

In particular, `Lemma 3(ii)` (`lem-osci`) of `arXiv:math-ph/0405018` is also false as stated because it retains only $\sum_{j,k} h_j^2 h_k^2 (2 - \delta_{j,k}) \langle \rho_{p,j}\rho_{p,k}\rangle_N$. Note that for $L = 6$ with $h_1 = h_2 = 1$, $\rho_1 = \rho_2 = 1/2$, the true quadratic form $\mathcal{Q}_6$ equals $9/4$ for $(\cos,\cos)$ and $5/4$ for $(\sin,\cos)$, whereas Schulz-Baldes's formula gives $3/2$.

### 5.2 Theorem 4B: Exact Corrected $\gamma_L$ Expansion with Explicit $\mathcal{O}(\lambda^4)$ Remainder

Assume $\mathcal{H} = \emptyset$ and $\mathbb{E}[V] = \mathbb{E}[V^3] = 0$, $\mathbb{E}[V^2] = 1$, $\mathbb{E}[V^4] = \mu_4 < \infty$. Let $v_n := U_n e_L \in \mathbb{C}^L$ (unit vector), let $z_n := U_{FO} v_n \in \mathbb{C}^L$ be its complex DFT amplitudes (so for $1 \le l < L/2$, $z_{n,l}$ and $z_{n,L-l}$ are the chiral amplitudes $z_l^\pm(n)$ of channel $l$, with $\rho_{L,l}(n) = |z_{n,l}|^2 + |z_{n,L-l}|^2$, and for simple channels $l \in \{0, L/2\}$, $\rho_{L,l}(n) = |z_{n,l}|^2$). Let $\mathcal{E}_c := \{0, \dots, \lfloor L/2 \rfloor\}$ and $c(r) := \min(r, L-r)$. Define the **exact corrected quadratic functional**:
$$\mathcal{Q}_L(z) := \sum_{j,k \in \mathcal{E}_c} h_j^2 h_k^2 (2 - \delta_{j,k}) \rho_{L,j}\rho_{L,k} + 2\sum_{\substack{j \in \mathcal{E}_c \\ 1 \le j < L/2}} h_j^4 |z_j|^2 |z_{L-j}|^2 + 2\,\mathbf{1}_{4\mid L}\, h_{L/4}^4 \operatorname{Re}\bigl(z_{L/4}^2 \overline{z_{3L/4}}^2\bigr) + 8\,\mathbf{1}_{2\mid L} \sum_{\substack{j,k \in \mathcal{E}_c \\ 1 \le j < k < L/2 \\ j+k=L/2}} h_j^2 h_k^2 \operatorname{Re}\bigl(z_j \overline{z_{L-j}} z_k \overline{z_{L-k}}\bigr).$$
(Equivalently, $\mathcal{Q}_L(z) = \sum_{r_1 + r_2 \equiv r_3 + r_4 \pmod L,\; \{c(r_1), c(r_2)\} = \{c(r_3), c(r_4)\}} h_{r_1} h_{r_2} h_{r_3} h_{r_4} z_{r_1} z_{r_2} \overline{z_{r_3}} \overline{z_{r_4}}$.)

Note that $\mathcal{Q}_L(z)$ satisfies the sharp universal deterministic bounds (since each $j = L/4$ term lies in $[\rho_{L,j}^2, 2\rho_{L,j}^2]$, each other degenerate $j$ lies in $[\rho_{L,j}^2, \frac{3}{2}\rho_{L,j}^2]$, and each unordered $j+k=L/2$ pair lies in $[2\rho_{L,j}\rho_{L,k}, 6\rho_{L,j}\rho_{L,k}]$):
$$\frac{1}{\max_{j \in \mathcal{E}_c} \sin^2\eta_j} \le \Bigl(\sum_{j \in \mathcal{E}_c} h_j^2 \rho_{L,j}\Bigr)^2 \le \mathcal{Q}_L(z) \le d_{\mathrm{ub}}\Bigl(\sum_{j \in \mathcal{E}_c} h_j^2 \rho_{L,j}\Bigr)^2 \le \frac{d_{\mathrm{ub}}}{\min_{j \in \mathcal{E}_c} \sin^2\eta_j},$$
where $d_{\mathrm{ub}} = 2$ for odd $L$ and $d_{\mathrm{ub}} = 3$ for even $L$. In particular, Schulz-Baldes's lower bound `Theorem 1(i)` (`theo-main`) remains true!

Define the momentum-filtered non-resonance gaps
$$\delta_{2}(L, E) := \min_{j,k} \bigl|1 - e^{i(\eta_j + \eta_k)}\bigr|, \qquad \delta_{4,\mathrm{diff}}(L, E) := \min_{\substack{r_1+r_2\equiv r_3+r_4\pmod L \\ \{c(r_1),c(r_2)\}\ne\{c(r_3),c(r_4)\}}} \bigl|1 - e^{i(\eta_{r_1}+\eta_{r_2}-\eta_{r_3}-\eta_{r_4})}\bigr|,$$
and $\delta_{4,L} := \min(\delta_{4,+}, \delta_{4,\mathrm{diff}})$. Define $Q_{4,\mathrm{osc}} := \sum_{r_1+r_2\equiv r_3+r_4,\, \{c(r_1),c(r_2)\}\ne\{c(r_3),c(r_4)\}} h_{r_1}h_{r_2}h_{r_3}h_{r_4}$ and $Q_{4,+} := \sum_{r_1+r_2+r_3+r_4\equiv 0} h_{r_1}h_{r_2}h_{r_3}h_{r_4} = Q_4$. Set
$$C_L(L, E; C_R, M_2, M_4) := C_R M_4 + \frac{406 M_2 h_{\mathrm{av}}^2 S_{\mathcal{E}}}{4\delta_2} + \frac{530 M_2 Q_4}{4L\delta_{4,+}} + \frac{1596 M_2 Q_{4,\mathrm{osc}}}{8L\delta_{4,L}} + \frac{1596 M_2 Q_4}{8L\delta_{4,+}}.$$

**Theorem 4B.** *Assume $\mathcal{H} = \emptyset$, $\delta_2 > 0$, $\delta_{4,L} > 0$, and $\mathbb{E}[V] = \mathbb{E}[V^3] = 0$, $\mathbb{E}[V^2] = 1$, $\mathbb{E}[V^4] = \mu_4 < \infty$. Set $\langle \mathcal{Q}_L \rangle_N := \frac{1}{N}\sum_{n=0}^{N-1} \mathbb{E}[\mathcal{Q}_L(z_n)]$ and $B_L := \frac{h_{\mathrm{av}}^2 S_{\mathcal{E}}}{2\delta_2} + \frac{Q_4}{2L\delta_{4,+}} + \frac{Q_{4,\mathrm{osc}}}{4L\delta_{4,L}} + \frac{Q_4}{4L\delta_{4,+}}$ (for $u_0 \sim \mathrm{Haar}(\mathcal{F}_L)$ independent of $(V_{n,m})$). Then for every integer $N \ge 1$,*
$$\left|\frac{1}{N}\sum_{n=1}^N \mathbb{E}\bigl[-\tfrac{1}{2}\log(1 + x_n)\bigr] - \frac{\lambda^2}{8L}\langle \mathcal{Q}_L \rangle_N\right| \le C_L\lambda^4 + \frac{\lambda^2 B_L}{N},$$
*and consequently, letting $N \to \infty$,*
$$\liminf_{N\to\infty} \frac{\lambda^2}{8L}\langle \mathcal{Q}_L \rangle_N - C_L\lambda^4 \le \gamma_L(L, E, \lambda) \le \limsup_{N\to\infty} \frac{\lambda^2}{8L}\langle \mathcal{Q}_L \rangle_N + C_L\lambda^4,$$
*where:*
1. *For all $\lambda > 0$ (including $\mathcal{N}(0,1)$), this holds with $C_R = C_R^{\mathrm{all}} := C_R^{\mathrm{in}} + C_R^{\mathrm{out}}$ (exact rational values certified in `verify.py`).*
2. *For bounded disorder $|V_{n,m}| \le M$ (including $\mathrm{Unif}[-\sqrt{3}, \sqrt{3}]$ with $M = \sqrt{3}$), this holds for all $0 < \lambda \le \frac{1}{7 h_{\max}^2 M}$ with $C_R = C_R^{\mathrm{in}}$, $M_2 = h_{\max}^4 M^2$, $M_4 = h_{\max}^8 M^4$.*

*In particular, for every $0 < \lambda < \lambda_+ := \sqrt{h_{\min}^4 / (8L C_L)}$ (capped at $\frac{1}{7 h_{\max}^2 M}$ in the bounded case),*
$$\gamma_L(L, E, \lambda) \ge \Bigl(\frac{h_{\min}^4}{8L} - C_L \lambda^2\Bigr)\lambda^2 > 0.$$

*Proof.* Since $M_n U_{n-1} = U_n \mathcal{R}_n$ with real upper-triangular $\mathcal{R}_n$ (positive diagonal), taking inverse-conjugate-transpose gives $(M_n^{-1})^* U_{n-1} = U_n (\mathcal{R}_n^{-1})^t$. Because $(\mathcal{R}_n^{-1})^t$ is lower triangular with $(L, L)$ entry $\mathcal{R}_{n,LL}^{-1}$, its $L$-th column yields the exact identities
$$\tilde v_n := (I_L - Z_n^*)^{-1} v_{n-1}, \qquad v_n = D \frac{\tilde v_n}{\|\tilde v_n\|}, \qquad \mathcal{R}_{n,LL} = \frac{1}{\|\tilde v_n\|}, \qquad \|\tilde v_n\|^2 = e_L^t (I_L + \Delta_n)^{-1} e_L.$$
Thus $\gamma_L = \lim_{N\to\infty} \frac{1}{N}\sum_{n=1}^N \mathbb{E}[-\frac{1}{2}\log(1 + x_n)]$, where $x_n := e_L^t (I_L + \Delta_n)^{-1} e_L - 1$, and $(1 + t_n)^{-1} \le \|\tilde v_n\| \le 1 + t_n$ deterministically.

*Step 1 (Taylor remainder $C_R$).* On $\{t_n \le 1/7\}$, we have $\|\Delta_n\| \le 2t_n + t_n^2 \le \frac{15}{7} t_n \le \frac{15}{49} < \frac{1}{3}$, so $|x_n| \le \frac{15/49}{34/49} = \frac{15}{34} < \frac{1}{2}$. Expanding $(I_L + \Delta_n)^{-1} = I_L - \Delta_n + \Delta_n^2 - \Delta_n^3 + \Delta_n^4(I_L + \Delta_n)^{-1}$ gives $x_n = x_1 + x_2 + x_3 + r_x$ with $x_1 = -\lambda A_{n,LL}$ ($|x_1| \le t_n$), $x_2 = \lambda^2((A_n^2)_{LL} - B_{n,LL})$ ($|x_2| \le 2t_n^2$), $x_3 = \lambda^3(-(A_n^3)_{LL} + (A_n B_n + B_n A_n)_{LL})$ ($|x_3| \le 3t_n^3$), and $|r_x| \le c_{rx} t_n^4$ where $c_{rx} = 1 + 3 + \frac{3}{7} + \frac{1}{49} + (\frac{15}{7})^4 \frac{49}{34}$. Setting $q_1 = -\frac{1}{2} x_1$, $q_2 = -\frac{1}{2} x_2 + \frac{1}{4} x_1^2$, $q_3 = -\frac{1}{2} x_3 + \frac{1}{2} x_1 x_2 - \frac{1}{6} x_1^3$, we have $\mathbb{E}[q_1] = \mathbb{E}[q_3] = 0$ (since $\mathbb{E}[V] = \mathbb{E}[V^3] = 0$). Using $|\log(1+x_n) - x_n + \frac{1}{2}x_n^2 - \frac{1}{3}x_n^3| \le \frac{x_n^4}{4(1-15/34)} = \frac{17}{38} x_n^4$ and $|x_n| \le \frac{105}{34} t_n$, together with $y_3 := x_3 + r_x$, yields $|-\frac{1}{2}\log(1+x_n) - q_1 - q_2 - q_3| \le C_R^{\mathrm{in}} t_n^4$ (exact rational arithmetic checked in `verify.py`). On $\{t_n > 1/7\}$, $|-\frac{1}{2}\log\|\tilde v_n\|^2| \le \log(1+t_n) \le t_n \le 343 t_n^4$, $|q_1| \le \frac{343}{2} t_n^4$, $|q_2| \le \frac{245}{4} t_n^4$, and $|q_3| \le \frac{56}{3} t_n^4$, giving $C_R^{\mathrm{out}} = 343 + \frac{343}{2} + \frac{245}{4} + \frac{56}{3}$.

*Step 2 (Exact evaluation of $\mathbb{E}[q_2 \mid u_{n-1}]$).* Write $u_{n-1} e_L = \binom{x_L}{y_L}$, $v_{n-1} = x_L + i y_L$. From $X X^t + Y Y^t = I_L$, $X X^t - Y Y^t = \operatorname{Re} S_{n-1}$, and $2 X Y^t = -\operatorname{Im} S_{n-1}$, direct expansion gives
$$\mathbb{E}_V\bigl[B_{n,LL} - (A_n^2)_{LL}\bigr] = \frac{1}{2}\operatorname{Re}\!\Bigl(v_{n-1}^t \mathbb{E}_V[W_n^2] v_{n-1} + v_{n-1}^t \mathbb{E}_V[W_n S_{n-1}^* W_n] v_{n-1}\Bigr),$$
and, since $A_{n,LL} = -2 x_L^t W_n y_L = -\sum_{m=0}^{L-1} V_{n,m} \operatorname{Im}\bigl((O H v_{n-1})_m^2\bigr)$,
$$\mathbb{E}_V[A_{n,LL}^2] = \frac{1}{2}\sum_{m=0}^{L-1} |(O H v_{n-1})_m|^4 - \frac{1}{2}\operatorname{Re}\sum_{m=0}^{L-1} (O H v_{n-1})_m^4.$$
Since $O H v_{n-1} = F H_c z_{n-1}$, expanding the fourth powers yields
$$\frac{1}{4}\mathbb{E}_V[A_{n,LL}^2] = \frac{1}{8L}\mathcal{Q}_L(z_{n-1}) + \frac{1}{8L}\sum_{\substack{r_1+r_2\equiv r_3+r_4 \\ \{c(r_1),c(r_2)\}\ne\{c(r_3),c(r_4)\}}} h_{r_1}h_{r_2}h_{r_3}h_{r_4}\, z_{r_1} z_{r_2} \overline{z_{r_3}} \overline{z_{r_4}} - \frac{1}{8L}\operatorname{Re}\sum_{r_1+r_2+r_3+r_4\equiv 0} h_{r_1}h_{r_2}h_{r_3}h_{r_4}\, z_{r_1} z_{r_2} z_{r_3} z_{r_4}.$$

*Step 3 (One-step error bounds for $v_n$).* Write $u_1 := Z_n^* v_{n-1} = -\frac{i\lambda}{2}(I_L + S_{n-1}^*) W_n v_{n-1}$ ($\|u_1\| \le t_n$) and $\alpha_n := \operatorname{Re}\langle v_{n-1}, u_1\rangle = -\frac{\lambda}{2} A_{n,LL}$ ($|\alpha_n| \le t_n/2$). Then $v_n = D(v_{n-1} + \lambda \delta v_n) + R_{2,n}$, where $\lambda \delta v_n := u_1 - \alpha_n v_{n-1}$ satisfies $\mathbb{E}[\delta v_n \mid u_{n-1}] = 0$ and $\|\lambda \delta v_n\| \le \|u_1\| \le t_n$.
- On $\{t_n \le 1/7\}$: $\tilde v_n = v_{n-1} + u_1 + w_2$ with $\|w_2\| \le \frac{t_n^2}{1-1/7} = \frac{7}{6} t_n^2$ and $\|\tilde v_n\| \le \frac{7}{6}$. Writing $\|\tilde v_n\|^2 = 1 + x_n = 1 + 2\alpha_n + x_{\mathrm{rest}}$, $|x_{\mathrm{rest}}| \le 2\|w_2\| + (\|u_1\|+\|w_2\|)^2 \le \frac{133}{36} t_n^2$ and $|x_n| \le \frac{15}{34}$. Since $f(x) = (1+x)^{-1/2}$ satisfies $|f''(x)| = \frac{3}{4}(1+x)^{-5/2} \le \frac{3}{4}(10/7)^5 < 5$ on $[-15/34, 15/34]$, we get $|\|\tilde v_n\|^{-1} - (1 - \alpha_n)| \le (\frac{5}{2}(\frac{105}{34})^2 + \frac{133}{72}) t_n^2 < 26 t_n^2$. Using $\|\tilde v_n\|^{-1}\tilde v_n - (v_{n-1} + u_1 - \alpha_n v_{n-1}) = (\|\tilde v_n\|^{-1} - (1-\alpha_n))\tilde v_n + (1-\alpha_n)w_2 - \alpha_n u_1$ gives $\|R_{2,n}\| \le (26\cdot\frac{7}{6} + \frac{15}{14}\cdot\frac{7}{6} + \frac{1}{2})t_n^2 = \frac{385}{12} t_n^2 < 33 t_n^2$, and $\|v_n - D v_{n-1}\| \le t_n + \frac{33}{7} t_n < 6 t_n$.
- On $\{t_n > 1/7\}$: $\|v_n - D v_{n-1}\| \le 2 \le 14 t_n$ and $\|R_{2,n}\| \le 2 + t_n \le 105 t_n^2$.

Thus unconditionally $c_v = 14$ and $d_v = 105$ (and for $S_{c,n}$, $c_S = 4$, $d_S = 12$). Applying the telescoping product lemma yields:
- $m = 2$ (for $z_r z_{-r}$ in $v_{n-1}^t \mathbb{E}[W_n^2] v_{n-1}$, phase $e^{2i\eta_r}$): constant $2(105) + 14^2 = 406$;
- $m = 3$ (for $z_{r_1} z_{r_4} S^*_{c, r_2, -r_3}$ in $v_{n-1}^t \mathbb{E}[W_n S_{n-1}^* W_n] v_{n-1}$, phase $e^{i(\eta_{r_1}+\eta_{r_2}+\eta_{r_3}+\eta_{r_4})}$ with $r_1+r_2+r_3+r_4 \equiv 0 \pmod L$): constant $(2\cdot 105 + 12) + (14^2 + 2\cdot 14\cdot 4) = 530$;
- $m = 4$ (for both oscillating quartic sums of $z$): constant $4(105) + 6(14^2) = 1596$.

Dividing each Cesàro sum by its minimum phase gap (whose telescoping boundary terms are bounded by $\frac{2}{N}$ per term, summing to $\frac{\lambda^2 B_L}{N}$) yields both the finite-$N$ bound and, upon taking $N \to \infty$, the asymptotic sandwich with error $C_L\lambda^4$. $\square$

### 5.3 Theorem 4C: Rigorous Disproof of `arXiv:math-ph/0405018` Theorem 3 and `arXiv:cond-mat/0405125` Eq. (7) at $(L, E) = (3, 3/4)$

**Theorem 4C.** *Take $L = 3$ and $E = 3/4$ (corresponding to $E_{\mathrm{SB}} = -3/4$ in `arXiv:math-ph/0405018`), with any i.i.d. single-site law satisfying $\mathbb{E}[V] = \mathbb{E}[V^3] = 0$, $\mathbb{E}[V^2] = 1$, $\mathbb{E}[V^4] < \infty$ (in particular both $\mathrm{Unif}[-\sqrt{3}, \sqrt{3}]$ and $\mathcal{N}(0,1)$). Then:*
1. *All channels are elliptic ($\mu_0 = -5/4$, $\mu_1 = \mu_2 = 7/4$, $h_0^2 = 8/\sqrt{39}$, $h_1^2 = 8/\sqrt{15}$), and all nontrivial 2-phase and 4-phase resonance conditions hold ($\delta_2 \ge 0.9682458365$, $\delta_{4,L} = \delta_{4,+} \ge 0.7609396643$, and all 12 nontrivial combinations of $\{\eta_0, \eta_1\}$, including $l = 0$, are strictly nonzero).*
2. *There exist $c_0 > 0$ and $\lambda_0 > 0$ such that for all $\lambda \in (0, \lambda_0)$,*
   $$\liminf_{N\to\infty} \frac{1}{N}\sum_{n=0}^{N-1} \mathbb{E}\bigl[|z_1^+(n)|^2 |z_1^-(n)|^2\bigr] \ge c_0 > 0,$$
   *where $z_1^\pm = (z_{c,1}, z_{c,2})$. Consequently, denoting Schulz-Baldes's claimed expression by $\mathcal{Q}_3^{\mathrm{SB}} := \sum_{j,k\in\{0,1\}} h_j^2 h_k^2 (2-\delta_{j,k})\rho_{3,j}\rho_{3,k}$,*
   $$\liminf_{\lambda \to 0^+} \frac{1}{\lambda^2}\Bigl(\gamma_3\bigl(\tfrac{3}{4}, \lambda\bigr) - \limsup_{N\to\infty} \frac{\lambda^2}{24}\langle \mathcal{Q}_3^{\mathrm{SB}}\rangle_N\Bigr) \ge \frac{2 h_1^4}{24} c_0 = \frac{16}{45} c_0 > 0.$$
   *Hence `arXiv:math-ph/0405018` Theorem 3 (`theo-Lyapasymp`, which covers all $L \ge 3$ including odd $L$) is strictly false as stated. (Note: `arXiv:cond-mat/0405125`, `paper.tex` line 172, adds "For simplicity, let us also choose $L$ even" before presenting Eq. (7) as a recall of `0405018` Theorem 3, while itself specializing Eq. (7) to $L = 1$; thus $(3, 3/4)$ refutes Eq. (7) viewed as the general odd/even formula, whereas our Lemma 1(ii)–(iv) and Lemma 3(ii) counterexamples in Section 5.1 also hold directly at even $L = 4, 6, 8$.)*

*Proof.* Set $p_+(U) := |z_1^+(U)|^2$, $p_-(U) := |z_1^-(U)|^2$, $f(U) := p_+(U) p_-(U)$, and $\rho_1(U) := p_+(U) + p_-(U)$, all smooth functions of the last column $v_c = U_c e_3 \in \mathbb{S}^5 \subset \mathbb{C}^3$ on $\mathcal{F}_3 \cong \mathrm{U}(3)$ and strictly invariant under $U \mapsto D U$. Suppose for contradiction that there exists a sequence $\lambda_k \to 0^+$ with $\liminf_{N\to\infty} \langle f \rangle_{\lambda_k, N} \to 0$. Choosing $N_k$ large enough that $\langle f \rangle_{\lambda_k, N_k} \le \liminf_N \langle f \rangle_{\lambda_k, N} + 1/k$ and $(N_k \lambda_k^2)^{-1} \le 1/k$, let $\mu_k$ be the Cesàro law of $(U_{c,n})_{n=0}^{N_k - 1}$ on the compact manifold $\mathcal{F}_3 \cong \mathrm{U}(3)$. Passing to a weak-* convergent subsequence $\mu_k \rightharpoonup \mu$ gives a Borel probability measure $\mu$ on $\mathcal{F}_3$ such that:
- $\int f\, d\mu = 0$, hence $\mu(\{f = 0\}) = 1$;
- $D_* \mu = \mu$ (for any $h \in C^\infty(\mathcal{F}_3)$, $\int (h \circ D - h)\, d\mu_k = \mathbb{E}[h(U_{c,N_k})-h(U_{c,0})]/N_k + \mathcal{O}(\lambda_k^2) \to 0$);
- $\int \mathcal{L}_0(h)\, d\mu = 0$ for each $h \in \{f, \rho_1\}$, where $\mathcal{L}_0(h)(U) := \mathbb{E}_V\bigl[dh(v_c)[B_2(U, W_1)] + \frac{1}{2} d^2 h(v_c)[\delta v_L, \delta v_L]\bigr]$. To justify uniform convergence $\mathcal{L}_\lambda(h) \to \mathcal{L}_0(h)$ on $\mathcal{F}_3$ (including for unbounded $V$ with $\mathbb{E}[|V|^3] < \infty$), expand $\tilde v_n = (I_3 - Z_n^*)^{-1} v_{n-1} = v_{n-1} + u_1 + u_2 + w_3$ on $\{t_n \le 1/7\}$ (with $u_j = (Z_n^*)^j v_{n-1}$, $\|w_3\| \le \frac{7}{6} t_n^3$) and $\|\tilde v_n\|^{-1} = (1 + x_n)^{-1/2} = 1 - \frac{1}{2} x_1 + (-\frac{1}{2} x_2 + \frac{3}{8} x_1^2) + \mathcal{O}(t_n^3)$ (since $|x_n| \le \frac{15}{34}$), obtaining $D_c^{-1} v_{c,n} = v_{c,n-1} + \lambda \delta v_L + \lambda^2 B_2(U_{c,n-1}, W_n) + R_{3,n}$ with $\delta v_L$ linear in $V(n)$, $B_2$ quadratic in $V(n)$ ($\|\lambda^2 B_2\| \le C_2 t_n^2$), and $\|R_{3,n}\| \le C_3 t_n^3$ uniformly in $U_{c,n-1} \in \mathcal{F}_3$. By $C^3$ regularity of $h$ on $\mathbb{S}^5$, on $\{t_n \le 1/7\}$ we have $|h(D_c^{-1} v_{c,n}) - h(v_{c,n-1}) - \lambda\, dh[\delta v_L] - \lambda^2(dh[B_2] + \frac{1}{2} d^2 h[\delta v_L, \delta v_L])| \le C' t_n^3$; on $\{t_n > 1/7\}$, $|h(D_c^{-1} v_{c,n}) - h(v_{c,n-1})| \le 2\|h\|_\infty$ and the subtracted degree-1 and degree-2 terms are bounded by $C''(t_n + t_n^2)$, so $1 < 7 t_n$ gives the same bound $\le C''' t_n^3$. Taking $\mathbb{E}_V$ kills $\lambda\, dh[\delta v_L]$ (as $\mathbb{E}[V] = 0$), and dividing by $\lambda^2$ gives $\sup_{U \in \mathcal{F}_3} |\mathcal{L}_\lambda(h)(U) - \mathcal{L}_0(h)(U)| \le \max(C', C''') \lambda\,\mathbb{E}[\|W_1\|^3] \to 0$ (since $\|W_1\| \le h_{\max}^2 \sum_{m=0}^2 |V_{1,m}|$ and $\mathbb{E}[|V|^3] \le \mu_4^{3/4} < \infty$).

From Step 3 of Theorem 4B, $\delta v_L = -\frac{i}{2}(I_3 + S_c^*) W_c v_{c} + \frac{1}{2} A_{LL} v_c$. For the mode-$(\pm 1)$ unit vectors $w_\pm$, whenever $\langle w_\pm, v_c \rangle = 0$ we have $\langle w_\pm, \delta v_L \rangle = -\frac{i}{2}\langle (I_3 + S_c) w_\pm, W_c v_c\rangle$, so
$$g_\pm(U) := \mathbb{E}_V\bigl[|\langle w_\pm, \delta v_L \rangle|^2\bigr] = \frac{1}{4}\sum_{m=0}^2 \bigl|\bigl(F H_c (I_3 + S_c) w_\pm\bigr)_m\bigr|^2 \cdot \bigl|(F H_c v_c)_m\bigr|^2 \ge 0.$$
**Claim:** $G_\pm(U) := \sum_{r=0}^2 g_\pm(D^r U) > 0$ for every $U \in \mathcal{F}_3$ with $\langle w_\pm, v_c(U) \rangle = 0$.

*Proof of Claim (for $w_-$; $w_+$ is identical by swapping $\pm 1$).* Assume for contradiction $g_-(D^r U) = 0$ for $r = 0, 1, 2$. Write $v_c = (v_0, z_+, 0)^t$ with $|v_0|^2 + |z_+|^2 = 1$. Then $(F H_c D^r v_c)_m = 3^{-1/2}(h_0 e^{ir\eta_0} v_0 + h_1 e^{ir\eta_1} z_+ e^{2\pi i m/3})$. Whether $z_+ = 0$ (all 3 entries nonzero) or $z_+ \ne 0$ (the 3 terms $e^{2\pi i m/3}$ are pairwise distinct), at least **two** of the three entries $m \in \{0, 1, 2\}$ are nonzero for every $r$. Hence for each $r \in \{0, 1, 2\}$, the vector $F H_c q_r$, where $q_r := e^{-ir\eta_1}(I_3 + D^{-r} S_c D^{-r}) D^r w_- = w_- + e^{-ir\eta_1} D^{-r} a$ and $a := S_c w_- = (a_0, a_+, a_-)^t$ ($\|a\| = 1$), vanishes at at least two sites $m \in \{0, 1, 2\}$, i.e., $F H_c q_r = c_r e_{m_r}$ for some $c_r \in \mathbb{C}$ and $m_r \in \{0, 1, 2\}$. Applying $F^*$ shows all three entries of $H_c q_r$ have equal modulus $|c_r|/\sqrt{3}$:
$$h_0 |a_0| = h_1 |a_+| = h_1 \bigl|1 + e^{-2ir\eta_1} a_-\bigr| \qquad (r = 0, 1, 2).$$
Because $|e^{-2i\eta_1} - 1| \ge 0.9682 > 0$ and $|e^{-4i\eta_1} - 1| \ge 1.6944 > 0$, the factors $1, e^{-2i\eta_1}, e^{-4i\eta_1}$ are pairwise distinct. Two distinct circles $|z| = R$ and $|z - 1| = |a_-|$ meet in at most two points, so equality for $r = 0, 1, 2$ forces $a_- = 0$. Then $h_1|a_+| = h_1 \implies |a_+| = 1 \implies a_0 = 0$ (since $\|a\| = 1$), contradicting $h_0|a_0| = h_1 > 0$. This proves the Claim.

On $\{f = 0\}$, $df(v_c)[\xi] = 2 p_+ \operatorname{Re}(\bar z_- \xi_-) + 2 p_- \operatorname{Re}(\bar z_+ \xi_+) = 0$ kills the $B_2$ term identically, leaving $\mathcal{L}_0(f)(U) = \frac{1}{2}\mathbb{E}_V[d^2 f(v_c)[\delta v_L, \delta v_L]] = p_+(U) g_-(U) + p_-(U) g_+(U) \ge 0$. Using $D_* \mu = \mu$ and $D$-invariance of $p_\pm$:
$$0 = \int_{\{f=0\}} \mathcal{L}_0(f)\, d\mu = \frac{1}{3}\int_{\{f=0\}} \bigl(p_+(U) G_-(U) + p_-(U) G_+(U)\bigr)\, d\mu.$$
Since $G_- > 0$ on $\{p_- = 0\}$ and $G_+ > 0$ on $\{p_+ = 0\}$, this forces $p_+ = p_- = 0$ (i.e., $\rho_1 = 0$) $\mu$-almost everywhere. On $\{\rho_1 = 0\}$ (where $z_+ = z_- = 0$), $d\rho_1(v_c)[\xi] = 2\operatorname{Re}(\bar z_+ \xi_+ + \bar z_- \xi_-) = 0$ again kills $B_2$, giving
$$0 = \int_{\{\rho_1=0\}} \mathcal{L}_0(\rho_1)\, d\mu = \frac{1}{3}\int_{\{\rho_1=0\}} \bigl(G_-(U) + G_+(U)\bigr)\, d\mu > 0,$$
a contradiction! Thus $\liminf_{N\to\infty}\langle f\rangle_{\lambda, N} \ge c_0 > 0$ for all $\lambda \in (0, \lambda_0)$. Since $\mathcal{Q}_3 - \mathcal{Q}_3^{\mathrm{SB}} = 2 h_1^4 f$ and $2 h_1^4 / 24 = (2 \cdot 64/15)/24 = 16/45$, choosing for each fixed $\lambda \in (0, \lambda_0)$ a sequence $N_k \to \infty$ attaining $\limsup_{N\to\infty}\langle \mathcal{Q}_3^{\mathrm{SB}}\rangle_N$ in the finite-$N$ bound of Theorem 4B yields
$$\gamma_3\bigl(\tfrac{3}{4}, \lambda\bigr) \ge \limsup_{N\to\infty}\frac{\lambda^2}{24}\langle \mathcal{Q}_3^{\mathrm{SB}}\rangle_N + \frac{16}{45}\lambda^2\liminf_{N\to\infty}\langle f\rangle_N - C_L\lambda^4 \ge \limsup_{N\to\infty}\frac{\lambda^2}{24}\langle \mathcal{Q}_3^{\mathrm{SB}}\rangle_N + \frac{16}{45} c_0 \lambda^2 - C_L\lambda^4,$$
and dividing by $\lambda^2$ before letting $\lambda \to 0^+$ concludes the proof. $\square$

*(Remark on the Haar RPP ansatz of `arXiv:0910.5808`. If $v_c$ is distributed according to the Haar measure on the unit sphere in $\mathbb{C}^3$, then $\mathbb{E}[|z_j|^4] = \frac{2}{12}$, $\mathbb{E}[|z_j|^2|z_k|^2] = \frac{1}{12}$ ($j \ne k$), so $\mathbb{E}[\mathcal{Q}_3]/24 = S_{\mathcal{E}}^2 / 144 \in [0.2034165948, 0.2034165949]$, whereas $\mathbb{E}[\mathcal{Q}_3^{\mathrm{SB}}]/24 = (2 h_0^4 + 8 h_0^2 h_1^2 + 6 h_1^4)/288 \in [0.1737869652, 0.1737869653]$. The exact discrepancy is $\frac{2 h_1^4}{24}\cdot\frac{1}{12} = \frac{4}{135} = 0.0296296296\ldots$, a relative error of $14.56598\%$.)*

---

## 6. Theorem 5: Deterministic 2D Mourre–Virial Lower Bound on $\ell^2(\mathbb{Z}^2)$

**Theorem 5.** *Let $(H_\lambda u)(x) = \sum_{|y-x|_1 = 1} u(y) + \lambda V_x u(x)$ on $\ell^2(\mathbb{Z}^2)$ with deterministic bounded potential $|V_x| \le M$ (e.g., $M = \sqrt{3}$ for $\mathrm{Unif}[-\sqrt{3}, \sqrt{3}]$). Let $E' \in (-4, 4) \setminus \{0\}$, and suppose $u \in \ell^2(\mathbb{Z}^2)$ satisfies $\|u\|_2 = 1$, $H_\lambda u = E' u$, and $|x| u \in \ell^2(\mathbb{Z}^2)$. Setting $\bar x_j := \langle u, X_j u\rangle$ and $\sigma_j(u) := \|(X_j - \bar x_j) u\|_2$, for every $\lambda > 0$ with $\lambda M < \min(|E'|, 4 - |E'|)$,*
$$\sigma_1(u) + \sigma_2(u) \ge \frac{4 - (\,||E'| - 2| + \lambda M\,)^2}{4\lambda M}.$$

*Proof.* By bipartite gauge symmetry $u(x) \mapsto (-1)^{x_1+x_2} u(x)$, which flips $H_0 \mapsto -H_0$ and $E' \mapsto -E'$ while preserving $|V_x| \le M$ and $\sigma_j(u)$, assume $E' \in (0, 4)$. Let $(S_j w)(x) := w(x - e_j)$, $D_j := S_j - S_j^*$ ($j = 1, 2$), and $\widetilde X_j := X_j - \bar x_j$. Define the symmetric operator
$$A := \frac{1}{2}\sum_{j=1}^2 \bigl(\widetilde X_j (i D_j) + (i D_j) \widetilde X_j\bigr).$$
Because $|x| u \in \ell^2$ and $D_j$ shifts coordinates by $\pm e_j$, both $A u$ and $H_\lambda u = E' u$ lie in $\ell^2$ with $|x| H_\lambda u \in \ell^2$, and $H_\lambda$ is bounded self-adjoint; hence $\langle u, i[H_\lambda, A] u\rangle = 0$ and
$$-\langle u, i[H_0, A] u\rangle = \lambda \langle u, i[V, A] u\rangle.$$
In Fourier space ($k \in [-\pi, \pi]^2$), $H_0 = e_0(k) := 2\cos k_1 + 2\cos k_2$, $i D_j = 2\sin k_j$, and $\widetilde X_j = i\partial_{k_j} - \bar x_j$, so $-i[H_0, A] = -i[e_0, \frac{1}{2}\sum_j (\widetilde X_j (2\sin k_j) + (2\sin k_j)\widetilde X_j)] = \sum_j (2\sin k_j)^2 = 4(\sin^2 k_1 + \sin^2 k_2) = |\nabla e_0(k)|^2$ (since $[S_j, X_j] = -S_j$, $[S_j^*, X_j] = S_j^*$, hence $i[H_0, A] = D_1^2 + D_2^2 = -(i D_1)^2 - (i D_2)^2$).

For the potential commutator, since $[V, \widetilde X_j] = 0$, we have $i[V, A] = -\frac{1}{2}\sum_j (\widetilde X_j B_j + B_j \widetilde X_j)$ with self-adjoint $B_j := [V, D_j]$. As $([V, S_j] w)(x) = (V_x - V_{x-e_j}) w(x-e_j)$ has norm $\le 2M$ and likewise $\|[V, S_j^*]\| \le 2M$, we obtain $\|B_j\| \le 4M$, and therefore
$$|\langle u, i[V, A] u\rangle| \le \sum_{j=1}^2 \bigl|\operatorname{Re}\langle \widetilde X_j u, B_j u\rangle\bigr| \le 4M\bigl(\sigma_1(u) + \sigma_2(u)\bigr).$$
Now let $a = 2\cos k_1$, $b = 2\cos k_2$, $s = a + b = e_0(k) \in [-4, 4]$, and $d = a - b$. Since $a, b \in [-2, 2]$, we have $|d| \le 4 - |s|$, so
$$|\nabla e_0(k)|^2 = 8 - a^2 - b^2 = 8 - \frac{s^2 + d^2}{2} \ge 8 - \frac{s^2 + (4 - |s|)^2}{2} = |s|(4 - |s|).$$
For any $\alpha \ge 1$, minimize $f_\alpha(s) := |s|(4 - |s|) + \alpha(s - E')^2$ over $s \in [-4, 4]$:
- On $[-4, 0]$: $f_\alpha(s) = (\alpha - 1)s^2 - (4 + 2\alpha E')s + \alpha E'^2$ is strictly decreasing, so its minimum is $\alpha E'^2$ at $s = 0$.
- On $[0, 4]$: $f_\alpha(s) = (\alpha - 1)s^2 + (4 - 2\alpha E')s + \alpha E'^2$. If $E' = 2$, taking $\alpha = 1$ gives $f_1(s) = 4$ identically and $4 - \lambda^2 M^2 = 4 - (|E'-2| + \lambda M)^2$. If $E' \ne 2$, set $\alpha := 1 + \frac{|E'-2|}{\lambda M} > 1$. The vertex $s_* = \frac{\alpha E' - 2}{\alpha - 1}$ lies in $(0, 4)$ iff $\lambda M < \min(E', 4 - E')$, which holds by hypothesis, and yields
  $$f_\alpha(s_*) = \frac{\alpha E'(4 - E') - 4}{\alpha - 1} = E'(4 - E') - \frac{(E'-2)^2}{\alpha - 1} = 4 - (E'-2)^2 - |E'-2|\lambda M.$$
  (Note $f_\alpha(0) = \alpha E'^2 \ge f_\alpha(s_*)$ since $s_* \in (0, 4)$ is the global minimizer of the quadratic on $\mathbb{R}$.)

Since $\langle u, (H_0 - E')^2 u\rangle = \lambda^2 \|V u\|_2^2 \le \lambda^2 M^2$, we conclude
$$4\lambda M(\sigma_1(u) + \sigma_2(u)) \ge \langle u, \bigl(|\nabla e_0|^2 + \alpha(e_0 - E')^2\bigr) u\rangle - \alpha\lambda^2 M^2 \ge 4 - (E'-2)^2 - |E'-2|\lambda M - \Bigl(1 + \frac{|E'-2|}{\lambda M}\Bigr)\lambda^2 M^2 = 4 - (|E'-2| + \lambda M)^2.$$
Dividing by $4\lambda M$ finishes the proof. $\square$

*(Remark: Exponential-boost bound on $\ell(u)$.)* If $H_\lambda u = E' u$ with $|V_x| \le M$, $u \not\equiv 0$, and $-\limsup_{|x|_1 \to \infty} |x|_1^{-1}\log|u(x)| > \beta$ for some $\beta > 0$ with $2\cosh\beta - 2 > |E'|$, then $w(x) := e^{\beta x_1} u(x) \in \ell^2(\mathbb{Z}^2)$ satisfies $(H_0(\beta, 0) - E') w = -\lambda V w$, where $H_0(\beta, 0)$ is normal with Fourier symbol $2\cosh\beta\cos k_1 + 2\cos k_2 + 2i\sinh\beta\sin k_1$. Writing $t := |2\cosh\beta\cos k_1| \in [0, 2\cosh\beta]$ and $a := 2 + |E'| < 2\cosh\beta$, we have $|e_0(k_1+i\beta, k_2) - E'|^2 \ge \max(0, t - a)^2 + \tanh^2\beta(4\cosh^2\beta - t^2) =: g(t)$. For $t \in [a, 2\cosh\beta]$, $g$ is convex with $g'(2\cosh\beta) = 4\operatorname{sech}\beta - 2a < 0$, so $g(t) \ge g(2\cosh\beta) = (2\cosh\beta - a)^2$; for $t \in [0, a]$, $g(t) \ge g(a) = \tanh^2\beta(2\cosh\beta + a)(2\cosh\beta - a) > (2\cosh\beta - a)^2$ because $a(2\cosh^2\beta - 1) > 4\cosh^2\beta - 2 = 2\cosh\beta + 2(\cosh\beta - 1)(2\cosh\beta + 1) > 2\cosh\beta$. Hence $\operatorname{dist}(E', \sigma(H_0(\beta, 0))) = 2\cosh\beta - 2 - |E'|$ (attained at $\cos k_1 = \pm 1$), forcing $2\cosh\beta - 2 - |E'| \le \lambda M$ and proving $\ell(u) \ge [\operatorname{arccosh}(1 + (|E'| + \lambda M)/2)]^{-1} > 0$ (ruling out $\ell(u) = 0$ for all bounded potentials).

---

## 7. Certified Numerical Summary (`verify.py`)

All values below are certified via `flint.arb` (80 digits internal precision) with outward decimal rounding (`ROUND_FLOOR` for lower bounds `_lb`, `ROUND_CEILING` for upper bounds `_ub`) or exact `fractions.Fraction` arithmetic. Full JSON output is recorded in `check_output.txt`.

### All-Elliptic Benchmarks (Theorems 1, 3, 4B, 4C)

| $(L, E)$ | $S_{\mathcal{E}}^2 / (8L)$ | $C_{\mathcal{E}}^{\mathrm{unif}}$ (ub) | $\lambda_{\max,E}^{\mathrm{unif}}$ (lb) | $C_{\mathcal{E}}^{\mathrm{gauss}}$ (all $\lambda$, ub) | $C_L^{\mathrm{unif}}$ (ub) | $C_L^{\mathrm{gauss}}$ (all $\lambda$, ub) | $\lambda_+^{\mathrm{unif}}$ (lb) | $\lambda_+^{\mathrm{gauss}}$ (lb) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $(3, 3/4)$ | $[1.2204995691, 1.2204995692]$ | $6059.557138$ | $0.0559016994$ | $149990.050482$ | $222504.209330$ | $309994.975918$ | $0.0005543485$ | $0.0004696504$ |
| $(5, 1/20)$ | $[2.6066918852, 2.6066918853]$ | $349440.503981$ | $0.0256580071$ | $1099605.477185$ | $20303120.649243$ | $7515160.780974$ | $0.0000365975$ | $0.0000601539$ |

At $(L, E) = (3, 3/4)$: $\delta_2 \ge 0.9682458365$, $\delta_{4,+} = \delta_{4,L} \ge 0.7609396643$, $|e^{-2i\eta_1}-1| \ge 0.9682458365$, $|e^{-4i\eta_1}-1| \ge 1.6944302139$; for $\mathrm{Unif}[-\sqrt{3}, \sqrt{3}]$ at $\lambda = 10^{-3}$, $\lambda^{-2}\sum_{p=1}^3 \gamma_p(3, 3/4, 10^{-3}) \in [1.2144400120, 1.2265591263]$; leading $\gamma_3$ interval $\mathcal{Q}_3/24 \in [0.0683760683, 0.3555555556]$; Haar RPP discrepancy exactly $4/135$ ($[14.56598447\%, 14.56598448\%]$ relative error).

### Mixed Elliptic–Hyperbolic Strip Benchmarks at $E = 3/4$ (Theorems 1 and 2)

| $L$ | $(L_e, L_h)$ | $\bar b$ (ub) | $\sum_{\mathcal{H}} \eta_l$ | $\lambda_{\mathrm{sep}}^{\mathrm{unif}}$ (lb) | $\beta_+ - \beta_e$ (lb) | $S_{\mathcal{E}}^2 / (8L)$ | $-S_{\mathcal{H}}^2 / (8L)$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $5$ | $(3, 2)$ | $1.4041480616$ | $[1.1954408401, 1.1954408402]$ | $0.0231812998$ | $0.3067386996$ | $[0.2698452211, 0.2698452212]$ | $[-0.2488204400, -0.2488204399]$ |
| $8$ | $(5, 3)$ | $1.5312629246$ | $[1.6460393921, 1.6460393922]$ | $0.0121831497$ | $0.1858402249$ | $[0.4828185867, 0.4828185868]$ | $[-0.5433107921, -0.5433107920]$ |
| $12$ | $(9, 3)$ | $1.3929553691$ | $[2.2031384957, 2.2031384958]$ | $0.0230091175$ | $0.3659888758$ | $[1.4704682857, 1.4704682858]$ | $[-0.1489098177, -0.1489098176]$ |
| $16$ | $(11, 5)$ | $1.4275814519$ | $[3.1562045924, 3.1562045925]$ | $0.0121831497$ | $0.1858402249$ | $[1.3235761546, 1.3235761547]$ | $[-0.5394466734, -0.5394466733]$ |

*(The last two columns are the formal second-order elliptic and hyperbolic Lyapunov-sum coefficients predicted by the second-order Thouless formula $-\frac{L\lambda^2}{2}\operatorname{Re}(G_{L,0}(0,0; E+i0)^2) = \frac{\lambda^2}{8L}(S_{\mathcal{E}}^2 - S_{\mathcal{H}}^2)$, proved rigorously in Theorem 3 for $L_h = 0$ and corroborated numerically for $L_h > 0$ in `log.md`.)*

### Theorem 5 Benchmark on $\mathbb{Z}^2$

At $E' = 3/4$ and $\lambda M = 1/10$, the bound equals $871/160 = 5.44375$ exactly. At $E' = 3/4$, $\lambda = 1/10$, and $M = \sqrt{3}$ ($\mathrm{Unif}[-\sqrt{3}, \sqrt{3}]$), $\sigma_1(u) + \sigma_2(u) \ge 2.8499269326$.

---

## 8. References (Verified Directly)

1. H. Schulz-Baldes, *Perturbation theory for Lyapunov exponents of an Anderson model on a strip*, `arXiv:math-ph/0405018` (2004); published in *Geom. Funct. Anal.* **14**, 1089–1117 (2004). Cited directly from `arXiv:math-ph/0405018` (`lyap2.tex`): Theorem 1 (`theo-main`), Theorem 2 (`theo-Lyapsum`), Theorem 3 (`theo-Lyapasymp`), Lemma 1 (`lem-matrixel`), Lemma 2 (`lem-lagrangian`), Lemma 3 (`lem-osci`).
2. R. A. Römer and H. Schulz-Baldes, *Weak disorder expansion for localization lengths of quasi-1D systems*, `arXiv:cond-mat/0405125` (2004); published in *Europhys. Lett.* **68**, 247–253 (2004). Cited directly from `arXiv:cond-mat/0405125` (`paper.tex`): Eq. (7) (`eq-lyapexpansympgeneral`), Eq. (8) (`eq-approx`), Eq. (9) (`eq-envelop`).
3. R. A. Römer and H. Schulz-Baldes, *The random phase property and the Lyapunov spectrum for disordered multi-channel systems*, `arXiv:0910.5808` (2010); published in *J. Stat. Phys.* **140**, 122–153 (2010). Cited directly from `arXiv:0910.5808` (`randphase.tex`): Lemma 1 (`lem-secondmoments`).
4. P. Bourgade, *Random band matrices*, `arXiv:1807.03031` (2018), ICM proceedings survey.
5. A. Black, R. Drogin, and F. Hernández, *Self-consistent equations and quantum diffusion for the Anderson model*, `arXiv:2506.06468` (2025): Theorems 1.1 and 1.3 (quantum diffusion and finite-volume delocalization for Gaussian disorder on $\mathbb{Z}^d$, $d \ge 2$).
6. X. Lai and F. Yang, *Localization lengths for two-dimensional random band matrices: exponential lower bounds*, `arXiv:2609.24426` (2026).
