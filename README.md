# PC-90882: Bretherton's Law for Monotone Bubbles

Complete resolution of the main conjectures (**Milestone 1: E-mono**, **Milestone 2: L-mono**) and **Beyond 1** (automatic thinness without a thin-film hypothesis) of OpenPhysics Commons problem **PC-90882**, together with major results on **Beyond 2** (global neck recurrence, direct $N$-collar Stokes branches for every fixed $N \ge 0$, and exhaustion of finite limits under a uniform graph condition).

## Main Results (`OVERVIEW.md`, `paper.pdf`)

Let $\varepsilon = (3\mathrm{Ca})^{1/3}$ and let $(\kappa, \beta)$ be the constants of the increasing Landau–Levich orbit ($\kappa \approx 0.643$).

1. **Direct Existence of Monotone Bubbles — E-mono (`modules/independent.md`, `modules/stokes_local.md`, `modules/monotone.md`):** For every sufficiently small capillary number $\mathrm{Ca} > 0$, there exists a smooth monotone free-boundary Stokes solution satisfying
   $$\frac{h_\infty}{\varepsilon^2} = \kappa + O(\varepsilon^{1/3}),$$
   controlling both coordinate signs including the derivative sign along the infinite trailing film (proved directly in `modules/independent.md` via arclength curvature forcing, radial cap matching, weighted stream-function / Korn estimates, and relative tail sign control; with a shorter alternative building on `#6921` in `modules/monotone.md`).
2. **Automatic Thinness (Beyond 1) & Necessity — L-mono (`modules/ENERGY.md`, `modules/axis.md`, `modules/THIN.md`):**
   - Every sequence of monotone solutions with $\mathrm{Ca} \to 0$ automatically satisfies $h_\infty \to 0$ (removing the thin-film assumption, `modules/axis.md` §4 through (15)).
   - Every sequence of monotone solutions with $\mathrm{Ca} \to 0$ satisfies $h_\infty / \varepsilon^2 \to \kappa$ unconditionally, independently of `#6921`, any collar construction, or any perturbative neighborhood assumption.
3. **Multi-Collar Branches & Uniform-Graph Classification — Beyond 2 (`modules/neck.md`, `modules/finite_direct.md`, `modules/multicollar.md`, `modules/graph.md`):**
   - Proves global existence, uniqueness, exact Jacobian determinant $-a$, and subleading asymptotics $Q_N = (3\pi/\sqrt{2})^{2/3} N^{2/3} - \frac{1}{2} d N^{1/3} + o(N^{1/3})$, $A_N = d N^{1/3} + o(1)$ for the matched-neck recurrence starting from $(\kappa, \kappa\beta)$.
   - Constructs $N$-collar free-boundary Stokes families for every fixed $N \ge 0$ with $h_\infty / \varepsilon^2 \to A_N$ (`modules/finite_direct.md`, `modules/multicollar.md`).
   - Proves that every finite limit along any sequence of (possibly nonmonotone) solutions obeying a uniform graph condition $H = 1 - r = H(W)$ with $W = z + a(1-r)$ and $|H'| \le L$ belongs to $\{A_j : j \ge 0\}$, with sharp limiting angular-range lower bound $\pi/2 + \arcsin(A_{N-1}/A_N)$ attained by the constructed branches (`modules/graph.md`).
   - **Open part of Beyond 2:** Arbitrary embedded meridians lacking a uniform graph direction remain open.

## Relation to Earlier Submissions

- Explicitly credits and compares with **#6921** (PC-90720, pinned `3439fc59975159c2fc636335fbd2fa3e770e1ddb`) and **#7972** (PC-90882, pinned `0b316d4faa5c7a158d19a94d7e854ffc771f4dfc`). Our direct existence proof (`modules/independent.md`), necessity & automatic-thinness proof (`modules/ENERGY.md`, `modules/axis.md`, `modules/THIN.md`), and global neck recurrence from $(\kappa, \kappa\beta)$ (`modules/neck.md`) are self-contained and do not rely on `#7972`'s numerical enclosures or `#6921`'s existence branch (while `modules/monotone.md` and `modules/multicollar.md` provide alternative derivations adapting `#6921`).

## Repository Contents

- `paper.pdf`, `paper/main.pdf`, `paper/main.tex` — Compiled 48-page manuscript and LaTeX source.
- `OVERVIEW.md` — Dependency map and comparison table against prior work.
- `modules/` — Complete mathematical proof modules (10 files).
- `audit/` — Independent mathematical audit reports (`AUDIT.md`, `BLIND.md`, `INDEPENDENT.md`).
- `AI_TRAJECTORY.md`, `trace/session_trace.jsonl` — Derivation and independent audit trajectory.
- `CITATION.cff`, `SHA256SUMS` — Citation metadata and SHA-256 checksums.
