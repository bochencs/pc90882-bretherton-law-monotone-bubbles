# Bretherton’s law for monotone bubbles

Research notes on [PC-90882, Physics Commons issue 7307](https://github.com/OpenRSI-Foundation/physics-commons/issues/7307). The [local problem statement](https://github.com/OpenRSI-Foundation/physics-commons/issues/7307) specifies the geometry, Stokes stresses, far fields and the two monotonicity conditions. All results below concern that formulation. Put \(\varepsilon=(3\mathrm{Ca})^{1/3}\). The constants \(\kappa,\beta\) are those of the increasing Landau–Levich orbit in the question.

## Main task

**Existence, E-mono.** For every sufficiently small positive capillary number there is a monotone solution with
\[
       h_\infty/\varepsilon^2=\kappa+O(\varepsilon^{1/3}).
\]
The [direct construction](modules/independent.md) proves Milestone 1. It gives both coordinate signs, including the derivative sign on the infinite film where an absolute exponentially weighted error alone is insufficient. The [shorter proof](modules/monotone.md) derives the same assertion using the uncollared branch and local Stokes estimates of [B].

**Necessity, L-mono.** For any sequence of monotone solutions with \(\mathrm{Ca}\to0\) and \(h_\infty\to0\),
\[
                            h_\infty/\varepsilon^2\longrightarrow\kappa.
\]
This proof uses the solution class of the question directly. It is independent of [B], of the collar construction, and of any assumption that a given solution lies in a perturbative neighborhood of the classical branch. The [energy bound](modules/ENERGY.md), [axis and cap analysis](modules/axis.md), and [film analysis](modules/THIN.md) form a single argument. The order of the implications is given below.

Taken together, these are a candidate proof of the two statements in Milestone 2. They do not imply uniqueness of a monotone solution at a given capillary number.

## Beyond 1

Every sequence of monotone solutions at capillary numbers tending to zero has \(h_\infty\to0\). Thus the extra thinness assumption in L-mono can be removed. The proof of automatic thinness ends at [axis.md, equation (15)](modules/axis.md). It covers the case in which the bubble radius on the film itself tends to zero.

## Beyond 2

**The neck recurrence.** The [ODE proof](modules/neck.md) gives existence and uniqueness up to translation for all incoming data \(A>0,\ Q>A\), which include the initial pair \((\kappa,\kappa\beta)\). It puts every matched neck strictly above 1, derives
\(\det\partial(A_\pm,Q_\pm)/\partial(M,a)=-a\),
and iterates indefinitely. With \(q=(3\pi/\sqrt2)^{2/3}\) and a constant \(d>0\), it gives
\[
 Q_N=qN^{2/3}-\tfrac12 d N^{1/3}+o(N^{1/3}),\qquad
 \alpha_N=A_N=dN^{1/3}+o(1).
\]

**Existence for each fixed collar count.** The [direct multiple-collar construction](modules/finite_direct.md) gives, for every fixed \(N\ge0\), an \(N\)-collar family for all sufficiently small \(\mathrm{Ca}>0\) with \(h_\infty/\varepsilon^2\to A_N\). The solutions can be chosen continuously at positive capillary numbers. An [alternative construction](modules/multicollar.md) adapts the local estimates of [B]. The thresholds may depend on \(N\). This gives every predicted \(A_N\) as a finite limit point in the class without monotonicity.

**Exhaustion under a uniform graph condition.** The [classification proof](modules/graph.md) assumes there are fixed \(a>0,\ L<\infty\) along the sequence such that \(H=1-r\) is a graph of \(W=z+a(1-r)\) with \(|H'|\le L\). Then every finite limit belongs to \(\{A_j:j\ge0\}\). The radius and axial coordinate may both change direction. No bound on collar count, curvatures or the ratio of minimum thickness to film thickness is assumed. Each of the fixed-count branches satisfies the condition for suitable constants. Equivalently for sequences after subsequence extraction, it suffices that the range of the continuous meridian tangent angle stays below \(\pi\) by a positive gap. [Section 8](modules/graph.md) gives the sharp lower bound \(\pi/2+\arcsin(A_{N-1}/A_N)\) on the limiting angular range for each prescribed limit \(A_N,\ N\ge1\). The constructed branches attain it.

**Open part.** It remains to determine whether sequences of arbitrary embedded meridians lacking a uniform graph direction can have additional finite limit points.

## Order of the direct existence proof

1. [independent.md, §§1–3](modules/independent.md) separates off the exact cylindrical pressure gradient and prescribes the remaining curvature derivative in arclength. Perturb the increasing orbit on the incoming graph. Solve an integral equation from the axis on the radial cap, and continue backward on the spherical part. Matching curvature, first integral and scaled slope determines three parameters. Estimate (12) holds for the resulting prescribed surfaces.
2. [§4](modules/independent.md) solves one linear Stokes problem on each surface. Subtract the composite velocity and pressure (2), (13). A weighted stream function test and a Korn estimate give (16), uniformly in the choice of center. Local Stokes regularity gives the scaled bounds (19). The [supplement](modules/stokes_local.md) derives (17) from scalar estimates as an alternative to using the general elliptic system estimates.
3. [§§5–6](modules/independent.md) uses compactness of the map that assigns the derivative of the remaining normal stress. At a fixed point the normal and shear conditions hold exactly. Coupled difference quotients in the graph and flow, with absorption by small capillary number, yield smoothness.
4. [§7](modules/independent.md) localizes (16) again using the actual size of the film perturbation. On the infinite tail the component of the solution in the growing direction controls the remaining components. Its sign follows from the sign at a finite endpoint. The compact front, spherical part and radial cap supply the signs elsewhere.

## Order of the branch construction in Beyond 2

1. [neck.md](modules/neck.md) gives the neck parameters, their smooth dependence and the determinant needed at each join. The first integral determines the constant term of each end parabola.
2. [finite_direct.md, §§1–3](modules/finite_direct.md) uses fixed axial centers for these necks. It corrects the radial parameter on the cap to give a common \(C^{3,\gamma}\) meridian parameter through the junction. This part adapts the elementary collar comparison and matching computations from [multicollar.md, §§3–4](modules/multicollar.md), allowing the \(O(\varepsilon)\) slope error from a translated parabola and retaining the varying outgoing first integral.
3. [finite_direct.md, §§4–5](modules/finite_direct.md) uses the Stokes estimates of [independent.md, §4](modules/independent.md). A global Piola transform compares corrections without any dependence on the intervening pressure constants. This gives a strict contraction and a continuous selection. The sign argument for the trailing half-line precludes additional collars there.

## Order of the classification under the graph condition

1. [graph.md, §§1–3](modules/graph.md) adapts the weighted strip energy bound and local Stokes limit from [ENERGY.md](modules/ENERGY.md) and [THIN.md](modules/THIN.md). Global power balance first bounds the flux amplification at a narrow throat. A corrected tangent and the sign of the pressure gradient at subfilm thickness then give \(\inf H\ge c h_\infty\).
2. [§§4–5](modules/graph.md) identifies the first departure from the film and propagates pressure and the first integral from the inner orbit. The estimate for the first integral improves to \(o(\varepsilon^2)\) after matching.
3. [§§6–7](modules/graph.md) follows each limiting unduloid and obtains both incoming parameters for the next neck. The [neck theorem](modules/neck.md) determines the unique continuation. The first \(A_j\) at least as large as the candidate limit must equal it, since strict inequality forces a tangent incompatible with the uniform graph condition.

## Order of the necessity proof

The symbols \(H(W)\) and \(R(W)\) below refer to the physical thickness and radius in the sheared coordinate \(W=z+1-r\). The normalized inner orbit is denoted by \(B\) in the film analysis. The symbol \(k(W)\) in that note denotes a smoothed width. The limiting cap curvature is \(k_{\rm cap}\).

1. [ENERGY.md](modules/ENERGY.md) uses \(0\le H'\le1\), a divergence-free comparison field and local Korn estimates to bound the energy on strips of width comparable to \(H\). No uniform radius, curvature or length hypothesis enters.
2. [axis.md, §§1–3](modules/axis.md) derives \(\int_{B_{100a}}|D u|^2\le C\,a\) around the axial projection of any meridian point of radius at most \(a\), for small \(a\). Here \(C\) is an absolute constant. The proof tests with a radially weighted stream function. On the scale of a vanishing radius every limiting profile with positive radius is a cylinder or a plane. A continuous finite difference of the radius and the right angle at the nose exclude the cylindrical alternative.
3. [axis.md, §4 through (15)](modules/axis.md) excludes every sequence with thickness bounded below. The rest of the geometric argument up to \(0\le k_{\rm cap}\le2\) gives a limiting cap. To identify its pressure average use only the local estimates (1)–(2) of [THIN.md, §1](modules/THIN.md). At this stage no tangency at the wall has been assumed.
4. [THIN.md, §§1–4](modules/THIN.md) uses the strip energy directly. A pressure average and a smoothed angle give the thin-strip Stokes limit, the increasing inner orbit, and propagation of its pressure. Equations (6) and (11) exclude \(h_\infty/\varepsilon^2\to0\). These steps do not use the limiting cap. In particular the lower bound (12) precedes wall tangency.
5. [THIN.md, §§5–6](modules/THIN.md) combines that lower bound with the cap of step 3. Its estimate (15) forces \(k_{\rm cap}=2\). The final paragraphs of [axis.md](modules/axis.md) give an alternative proof of tangency using (12) and the local pressure estimates. Only one tangency proof is needed. At any fixed small thickness the pressure average consequently tends to 2. The upper estimate (14) excludes \(h_\infty/\varepsilon^2\to\infty\), and (13) determines every finite positive subsequential limit to be \(\kappa\).

Steps 1–5 are independent of both existence proofs and the multiple-collar construction.

## Earlier public results and scope of the changes

| Source | Result used or compared | Additional argument here |
|---|---|---|
| [B], Theorems 1–2 and §7 | One-collar and uncollared Stokes branches for PC-90720 with their limiting thicknesses. The uncollared theorem states no global monotonicity conclusion. | A direct existence proof uses arclength forcing, a radial cap and a compact fixed point argument. A relative tail estimate gives the missing derivative sign in both existence proofs. |
| [B], §§3–5 | Local neck matching near the first data, and a profile and Stokes construction with one collar. | An exact determinant for every matched neck and the modified collar transfer estimates (5)–(9) in multicollar.md allow simultaneous matching for every fixed finite number. |
| [S], Theorems 1–4 | Exact identities, ODE bounds, enclosures of the constants, and subunit necks for some data. | The necessity argument provides a priori control for arbitrary monotone Stokes solutions. The incoming-parabola argument excludes subunit necks for the specific data being matched. |
| [S], Theorem 5 and §6 | Existence and leading growth for chains starting in \(Q\ge4,\ Q/A\ge6\). | The argument from the actual initial data gives global uniqueness, all steps of the recursion and the first corrections. |

[B] [Physics Commons issue 6921](https://github.com/OpenRSI-Foundation/physics-commons/issues/6921), [pinned PC-90720 proof](https://github.com/wwwbxy123/physics-commons-solutions/blob/3439fc59975159c2fc636335fbd2fa3e770e1ddb/pc-90720/PROOF.md). The direct proof of E-mono adopts the cylindrical pressure split of [B] and proves the estimates it needs. The shorter proof in monotone.md uses the uncollared construction in [B], including the arbitrary-center energy inequality and local rescaling in (5.16) and (5.20). The construction in multicollar.md uses [B] with the modifications indicated there. The direct version in finite_direct.md credits [B] for the pressure split, first integral matching and Piola comparison. It derives the estimates using the direct existence proof and local collar calculations.

[S] [Physics Commons issue 7972](https://github.com/OpenRSI-Foundation/physics-commons/issues/7972), [pinned PC-90882 proof](https://github.com/DavetheSlayer/physics-commons-solutions/blob/0b316d4faa5c7a158d19a94d7e854ffc771f4dfc/pc-90882/proof.md). Its enclosures and verifier are not inputs to the present proof.

The two public submissions have AI-checked status in the local copies of their decision comments. That status does not extend to these research notes. These are local research drafts. They have not been formally verified or externally refereed.
