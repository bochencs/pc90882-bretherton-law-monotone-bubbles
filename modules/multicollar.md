# Arbitrarily many fixed collars in PC-90882

We prove the existence part of Beyond 2, using the analytic construction in Physics Commons issue 6921. The separate note on the neck recurrence supplies all the finite matching data. No interval computations on later necks are needed. We do not assert that these branches exhaust the thin-film solutions.

**Theorem.** For each fixed integer \(N\ge0\) there is a threshold \(\mathrm{Ca}_N>0\). For every \(0<\mathrm{Ca}<\mathrm{Ca}_N\) there is a solution in the full class with \(N\) collars and
\[
 \frac{h_\infty}{(3\mathrm{Ca})^{2/3}}
     = A_N+O_N(\mathrm{Ca}^{1/9}).
\]
In order from the film to the nose, the collars approach the unduloids with \(k_j^*=A_{j-1}/A_N\). In particular their minimum bubble radii approach \((A_N-A_{j-1})/(A_N+A_{j-1})\). These solutions can be chosen continuously for positive sufficiently small capillary number. The threshold and all constants can depend on \(N\).

**Dependence on earlier work.** Write [B] for pc-90720/PROOF.md at commit 3439fc59975159c2fc636335fbd2fa3e770e1ddb of wwwbxy123/physics-commons-solutions, cited by the question. It is an AI-checked public manuscript. We use its local ODE and Stokes estimates, including the proofs of the latter for the changes of geometry specified below. Equation and lemma numbers with a decimal point refer to [B]. The result rests on those estimates. The \(N=0,1\) existence assertions already appear there. For \(N=0\) see also the companion note on monotonicity. We give the construction for \(N\ge1\).

Two details prevent simply repeating its Lemma 4.3 verbatim. A neck after the first meniscus has a translated outgoing asymptotic parabola. Its outgoing slope error can be of order \(\varepsilon\), and the leading outgoing first integral now depends on the neck parameters. We prove a weaker, sufficient collar estimate accommodating both features.

## 1. The fixed reference domain

Use the definitions of [B, §§2–3] with the following changes. Set
\(\varepsilon=(3\mathrm{Ca})^{1/3}\), \(\tau=\varepsilon^{2/3}\), \(x_*=\tau/\varepsilon\), \(\gamma=1/2\). Index the front by 0 and the necks by \(1,\ldots,N\). Their reference positions satisfy
\[
 \xi_N=0,\qquad \xi_j-\xi_{j-1}=L_j^*:=L_{\rm und}(k_j^*)
 \quad(1\le j\le N).
\]
The companion neck theorem gives reference minimum data \((M_j^*,a_j^*)\) with \(M_j^*>1,\ a_j^*>0\), and smooth incoming and outgoing parameters in a neighborhood of each pair. Write \((U_j,V_j)=(A_+,Q_+)(M_j,a_j)\), \((D_j,E_j)=(A_-,Q_-)(M_j,a_j)\), and put \((U_0,V_0)=(\kappa,\kappa\beta)\). Use the vector
\[
 p=((M_j,a_j,\widehat L_j)_{j=1}^N,\alpha,\widehat b,\widehat c),
 \qquad p_*=((M_j^*,a_j^*,0)_{j=1}^N,A_N,Q_N,0).
\]
Set \(k_j=U_{j-1}/\alpha\), \(L_j=L_{\rm und}(k_j)+\tau\widehat L_j\), \(h_\infty=\alpha\varepsilon^2\). Work on a sufficiently small fixed closed ball about \(p_*\). All \(k_j\) range in a compact subinterval of \((0,1)\) since \(A_0<\cdots<A_N\). All curvatures and minimum radii used here are bounded away from zero for fixed \(N\). The inner profiles and their first variations have the uniform parabolic tail bounds of the neck theorem. Choose \(0<\sigma\le1/2\) strictly less than \(\inf_p1/\alpha\).

Take a small fixed \(\delta>0\) as in [B], reducing it so \(10\delta<\min_j L_j^*\), and use
\[
 z_p(\xi)=z_N+\xi-\sum_{j=1}^N (L_j-L_j^*)\chi_j(\xi),\qquad \xi\le2\delta.
\]
Here \(\chi_j=1\) up to \(\xi_{j-1}+3\delta\) and \(0\) from \(\xi_j-3\delta\) onward, with smooth transition. The parameter ball can be reduced after fixing \(\delta\) so \(1/2<z_p'<3/2,\ |\widehat L_j|,|\widehat c|<1/8\). Write \(z_i=z_p(\xi_i)\). Each \(3\delta\) neighborhood is translated rigidly, as is the left half-line. Beyond \(\xi=0\) use the nose chart (2.19) with \(z_N=-1+\nu(\xi_{\rm nose})\) in place of the old \(z_2\).

In (2.14) let \(\phi_d=0\) to the left of the front, and otherwise use the distance to the nearest center up to distance \(2\delta\), smoothly truncated between \(2\delta\) and \(3\delta\). Put \(d=(\varepsilon^2+\phi_d^2)^{1/2}\), \(e_{\rm dec}=\exp(\sigma\min(\xi-\xi_0,0)/\varepsilon)\). The cutoff \(\chi_{\rm lub}\) equals one on the film and within \(5\delta/4\) of each center, vanishing elsewhere beyond distance \(3\delta/2\). In particular \(z'_p=1\) on its support. Use (2.15)–(2.24) with these changes. In Definition 2.2 require the compact unduloid comparison on *each*
\([\xi_{j-1}+\delta/2,\xi_j-\delta/2]\), with reference \(1-r_{\rm und}(\xi-\xi_{j-1};k_j^*)\). Require the same thin-zone bounds on the film and within \(3\delta\) of each center. The small lower bound for the wall distance away from the thin zones is now \(c_N\delta^2\), since \(1-r_{\rm und}(s;k)=ks^2/2+O_N(s^4)\) by Lemma 3.4. All constants below may depend on these fixed choices.

## 2. Inner pieces and nose

Take any \(\|f\|_Y\le C_1\), with \(C_1\varepsilon^{2/3}\le1\). We use \(P=-\operatorname{div}_\Sigma n\), \(J\) from (2.5), and the differential equation
\[
 P'=\varepsilon^3\chi_{\rm lub}\,
 \frac{(1-h_\infty/h)(1-(h+h_\infty)/2)}{h^2\widetilde g(h)}+f.
 \tag{1}
\]
The first term is taken as zero off the cutoff support. A dot denotes differentiation along a parameter and forcing segment. Put \(D=|\dot p|+\varepsilon\|\dot f\|_Y\). Estimates below for variations also hold as difference estimates by integration.

Use the front solver of Lemma 4.1 on \((-\infty,\xi_0+\tau]\) and Lemma 4.2 on each \([\xi_j-\tau,\xi_j+\tau]\). We record why their estimates extend to this parameter set. For \(x=(\xi-\xi_i)/\varepsilon\) the inner unknown is
\[
 h=\alpha\varepsilon^2(H_i(x/\alpha)+v(x)),
\]
where here \(H_0\) denotes the normalized front and \(H_j\) the neck centered at its minimum. The operator (3.22) on the front has the same rescaled inverse since \(\sigma<\inf 1/\alpha\), the strict gap used in the negative-tail integrals. For the neck the zero-jet inverse follows by integrating three times and applying Gronwall with integrable coefficient \(C(1+x^2)|f_0'(H_i(x/\alpha))|\), \(f_0(y)=(y-1)/y^3\). This gives a bounded inverse into (3.21) for right sides \(O(\langle x\rangle^{-2})\), and norm \(O(x_*^2)\) for \(O(\langle x\rangle)\). The same bounds hold for first parameter variations of the inverse, by differentiating the equation and using the \(O(\langle x\rangle^{-6})\) coefficient variation at parabolic ends. The front coefficient variation is bounded at its film end.

In the ball of radius \(C_*\varepsilon^{4/3}\) in (3.20) or (3.21), \(H_i+v\) stays uniformly positive and comparable to \(1+x^2\) on parabolic ends, with argument \(x/\alpha\) understood. Formula (4.1) bounds the Taylor remainder there by \(C\|v\|^2\langle x\rangle^{-4}\), the geometry terms by \(C\varepsilon^2\langle x\rangle\), and the forcing by \(C C_1\varepsilon^2\langle x\rangle^{-2}\). On the film replace the powers by \(e^{\sigma x}\). The same bounds hold after a unit parameter derivative at fixed \(v,f\). The \(v\)-derivative replaces \(\|v\|^2\) by \(C\|v\|\) in the first bound and preserves the other two orders, directly from the denominators in (4.1). Thus the contraction gives
\[
 \|v\|+\|\partial_p v\|\le C\varepsilon^{4/3},\qquad
 \|\partial_f v[\dot f]\|\le C\varepsilon^2\|\dot f\|_Y .
\]
The differentiations follow by the implicit function theorem on these fixed spaces, because no forcing argument moves.

At an endpoint \(\xi_i+s,\ s=\pm\tau\), use \(A,Q=U_i,V_i\) on the right and \(D_i,E_i\) on the left. Then
\[
 \begin{split}
 h&=\tfrac12(A/\alpha)s^2+O(\varepsilon\tau),&
 h'&=(A/\alpha)s+O(\varepsilon),\\
 P&=1+A/\alpha+O(\varepsilon),&
 J&=\varepsilon^2 Q+O(\varepsilon^{7/3}).
 \end{split}                                                       \tag{2}
\]
The remainders have the same orders after a unit parameter derivative. For a unit forcing variation the four errors have derivatives bounded by \(C\) times \(\varepsilon^{10/3},\varepsilon^{8/3},\varepsilon^2,\varepsilon^{10/3}\), respectively. Indeed the end-parabola remainders in inner coordinates are \(O(|x|^{-1-j})\) after \(j=0,1,2\) derivatives in \(x\). The center shift contributes \(O(\varepsilon)\) to the physical slope. For \(J\), formula (2.5) gives
\(J=h h''-h'^2/2+O(\tau^4)\)
since \(h=O(\tau^2), h'=O(\tau), h''=O(1)\). The first two terms combine to \(\varepsilon^2(Q+O(x_*^{-1}))\) for the unperturbed inner profile. The \(v\) error is \(O(\tau^2\varepsilon^{4/3})\). Differentiating the exact formula gives the stated forcing estimate. This derivation keeps the parameter dependence of \(Q\).

Use Lemma 4.4 for the nose with parameters \((\alpha,\widehat b,\widehat c)\) and \(K_0=2+2\varepsilon^2\widehat b\). Its proof uses only boundedness of \(\alpha,\widehat b\) in the thin terms, smallness of \(\varepsilon^2\widehat b\), and small \(|\widehat c|\). In particular \(h_\infty/h\le C_N\varepsilon^{2/3}\) on \([\tau,2\delta]\). The polar solution and the reference sphere are unchanged. At \(\tau\), (4.21)–(4.25) give
\[
 P=2+O(\varepsilon),\quad
 \varepsilon^{-2}J=\widehat b+O(\varepsilon^{1/3}),\quad
 h'/\tau=1-\widehat c+O(\varepsilon).
 \tag{3}
\]
All three remainders have parameter derivatives \(O(\varepsilon^{1/3})\) and unit forcing variations \(O(\varepsilon)\).

## 3. The uniform collar transfer for fixed \(N\)

On \([\xi_{j-1}+\tau,\xi_j-\tau]\) solve (4.11), or equivalently (1) and
\[
 h''=\frac{z_p''}{z_p'}h'+(z_p')^2
 \big((1+m^2)^{3/2}P-(1+m^2)/(1-h)\big),\qquad m=h'/z_p',
 \tag{4}
\]
starting with the data of the preceding inner piece. Use the comparison
\[
 b(\xi)=1-r_{\rm und}(z_p(\xi)-z_{j-1};k_j),\qquad K=1+k_j,\qquad
 w=h-b,\quad q=P-K .
\]
The reference satisfies (4) exactly with constant \(K\), and \(J(b,b'/z_p',K)=0\) in the thickness notation. Near the right end its argument modulo the period is \(\xi-\xi_j+\tau\widehat L_j\), and near the left end it is \(\xi-\xi_{j-1}\). Thus \(b\asymp d^2,\ 1-b\ge c,\ |b'|\le Cd\) on the collar. Unit parameter variations of \(b,b',b''\) are bounded by \(C d^2,Cd,C\), respectively. In particular the period variation does not produce an order-one displacement near the right end.

We prove
\[
 \begin{split}
 |q|+|w'|+|w''|&\le C\varepsilon,\qquad
 |w|\le C\varepsilon d,\\
 |J-\varepsilon^2 V_{j-1}|&\le C\varepsilon^{7/3}.
 \end{split}                                                       \tag{5}
\]
Initially \(w=O(\varepsilon\tau),\ w'=O(\varepsilon),\ q=O(\varepsilon)\) by (2). Continue as long as \(|w|\le\frac12\min(b,1-b)\) and \(|w'|\le1\). Equation (1) yields
\[
 |q'|\le C\varepsilon^3(d^{-4}+C_1d^{-2}),\quad
 |q|\le C\big(\varepsilon+\varepsilon^3\tau^{-3}
                      +C_1\varepsilon^3\tau^{-1}\big)\le C\varepsilon .
\]
Here \(\int d^{-m}\le C_m\tau^{1-m}\) for \(m>1\) on this interval. Gronwall on (4) gives \(|w|+|w'|+|w''|\le C\varepsilon\). By (2.6),
\(J'=(h-h^2/2)P'\), so the total change of \(J\) is at most \(C\varepsilon^3(\tau^{-1}+C_1)\le C\varepsilon^{7/3}\).

Near either end \(z_p'=1\). Define
\[
 J_0(h,m)=(1-h)(1+m^2)^{-1/2}-1+K(h-h^2/2).
\]
Subtracting \(J_0(b,b')=0\) gives
\[
 a_0 w+a_1 w'=J-q(h-h^2/2),                                        \tag{6}
\]
where \(a_0,a_1\) are the segment averages of its partial derivatives. Since \(h=O(d^2)\), \(h'=O(d)\), we have \(a_0=k_j+O(d^2)\ge c>0\) and \(|a_1|\le Cd\) after fixing \(\delta\) sufficiently small. Hence \(|w|\le C(\varepsilon^2+\varepsilon d)\le C\varepsilon d\), also true on the middle by Gronwall. As \(\varepsilon/d\le\varepsilon^{1/3}\), these bounds improve the continuation inequalities strictly. This proves global existence on the collar and (5).

For variations normalize \(D\le1\), take \(X=\sup|\dot w|/d^2\) on this collar, and abbreviate \(V=V_{j-1}\). The data are differentiable by ordinary ODE dependence. From (1),
\[
 |\dot q'|\le C\varepsilon^3 d^{-4}(1+X)
                       +\varepsilon^3\|\dot f\|_Y d^{-2}.
\]
This uses \(|\dot h|\le C d^2(1+X)\), \(|\dot h_\infty|\le\varepsilon^2\). By (2) and integration, \(|\dot q|\le C\varepsilon(1+X)\). Subtract the reference equation in (4) before differentiating. On the uniform compact range of its smooth coefficients, the forcing for the linearized difference equation is bounded by
\(C(|\dot q|+|w|+|w'|+|q|)\)
in addition to bounded multiples of \(|\dot w|+|\dot w'|\). This uses the uniform bounds on parameter derivatives of \(b,b',z_p',z_p'',K\). Equation (2) and Gronwall give
\[
 |\dot w|+|\dot w'|+|\dot w''|\le C\varepsilon(1+X).
\]
Differentiating \(J'=(h-h^2/2)q'\), integrating, and retaining the initial leading term gives
\[
 |\dot J-\varepsilon^2\dot V|
 \le C\varepsilon^{7/3}(1+X)+C\varepsilon^3\|\dot f\|_Y.             \tag{7}
\]
In (6) these bounds give \(|\dot a_0|\le C(1+X)\), \(|\dot a_1|\le Cd(1+X)\), since \(\varepsilon\le d\). The term from differentiating \(K\) is included in \(\dot a_0\). By (5)–(7), \(|\dot w|\le C(\varepsilon^2+\varepsilon d)(1+X)\) near either end, which also holds on the middle. Division by \(d^2\) gives \(X\le C\varepsilon^{1/3}(1+X)\). Absorbing proves
\[
 |\dot q|+|\dot w'|+|\dot w''|\le C\varepsilon D,\qquad
 |\dot w|\le C\varepsilon d D,\qquad
 |\dot J-\varepsilon^2\dot V|
 \le C\big(\varepsilon^{7/3}|\dot p|+\varepsilon^3\|\dot f\|_Y\big).
 \tag{8}
\]
In particular at the right endpoint,
\[
 P=1+k_j+O(\varepsilon),\quad
 J/\varepsilon^2=V_{j-1}+O(\varepsilon^{1/3}),\quad
 h'/\tau=-k_j(1-\widehat L_j)+O(\varepsilon^{1/3}).                 \tag{9}
\]
All three errors have \(O(\varepsilon^{1/3})\) unit parameter derivatives and \(O(\varepsilon)\) unit forcing variations. No cancellation of a leading pressure error is required.

## 4. Simultaneous matching

Compare \(P,J/\varepsilon^2,h'/\tau\) between the right end of each collar and the next inner piece. Compare the last inner piece with the nose, reversing the slope difference at this final join as in (4.28). By (2), (3), and (9), the matching map is \(G_0(p)+\mathcal E(p,f)\). Its leading rows in triples are
\[
 \left(\frac{U_{j-1}-D_j}{\alpha},\
       V_{j-1}-E_j,\
       \frac{D_j-U_{j-1}}{\alpha}+k_j\widehat L_j\right)
       \quad(1\le j\le N)
\]
and
\[
 \left(\frac{U_N}{\alpha}-1,\
       V_N-\widehat b,\
       1-\widehat c-\frac{U_N}{\alpha}\right).
\]
Moreover \(|\mathcal E|+\|\partial_p\mathcal E\|\le C\varepsilon^{1/3}\) and the forcing Lipschitz constant is \(C\varepsilon\) in \(Y\). The leading map vanishes at \(p_*\). Its derivative there is block lower triangular, since the \(\alpha\) derivative vanishes in the first \(N\) triples and each outgoing pair depends only on its own minimum data. By the companion determinant formula the \(j\)-th diagonal block has determinant
\[
 \frac{k_j^*}{A_N}
 \det\frac{\partial(D_j,E_j)}{\partial(M_j,a_j)}
 =-\frac{k_j^* a_j^*}{A_N}\ne0.
\]
The final determinant is \(-1/A_N\). Hence the map
\(p\mapsto p-DG_0(p_*)^{-1}(G_0(p)+\mathcal E(p,f))\)
is a contraction mapping the closed ball of radius \(C\varepsilon^{1/3}\) around \(p_*\) to itself for a sufficiently large fixed \(C\) and small \(\varepsilon\). This gives \(p(f)\) with Lipschitz constant \(O(\varepsilon)\). At a join the common slope and curvature determine thickness from \(J\), because \(\partial_h J=-(1+h'^2)^{-1/2}+P(1-h)\) is bounded below by a positive constant near the reference data. The initial joins match by the choice of data in (4). Equations (1), (4) therefore give \(C^{3,\gamma}\) matching and (2.23) globally, with the integration constant determined at the film.

The resulting profile map \(\mathcal S\) satisfies the modified Definition 2.2 and (4.29). Here are details of the uniformity. The inner bounds, (5), and Lemma 4.4 give \(c d^2\le h\le C d^2,\ 1-h\ge c\) on the graph portion. They bound derivatives through order two in (2.20). For differences, (8) and the reference variation bounds give
\[
 |\Delta(h-h_\infty)^{(m)}|
 \le C d^{2-m}e_{\rm dec}\big(|\Delta p|+\varepsilon\|\Delta f\|_Y\big),
 \qquad 0\le m\le2,
\]
on collars. The inner estimates and (4.21)–(4.24) give the same bounds on the other graph pieces, and the corresponding unweighted nose bound. Differentiating (4) once and using (1) gives the order-three estimates. In detail, the lubrication term has scaled \(C^\gamma\) norm at most \(C\varepsilon^3 d^{-4} e_{\rm dec}\) on intervals of length \(d^2\), using \(h'\) and \(h\asymp d^2\), and its difference has the same bound times \(|\Delta p|+\varepsilon\|\Delta f\|_Y\). The forcing has scaled norm \(C_1\varepsilon^3 d^{-2}e_{\rm dec}\), and the difference uses \(\|\Delta f\|_Y\) instead of \(C_1\). The lower-order terms in the differentiated equation use the order-three sup bound just obtained to control the Hölder seminorm of \(h''\). Multiplying by \(d\) gives (2.20) and (4.29), since \(d\ge\varepsilon\). Splitting chords at joins costs only a fixed factor. On the compact collar intervals the same equations and (5) give the required \(O(\varepsilon^{1/3})\) comparison, using \(|p-p_*|\le C\varepsilon^{1/3}\).

In the inner pieces the unperturbed physical curvature \(h_{zz}=H_i''/\alpha\) lies between zero and \(U_i/\alpha\), at most \(1+o(1)\) on matched solutions. The correction tends uniformly to zero. In the adjacent outer neighborhoods the reference second derivatives are at most 2 in absolute value for small \(\delta\), and the errors tend to zero by (5), (4), and Lemma 4.4. The slopes tend to zero at each center and \(h=O(\varepsilon^2)\) there. More precisely the outer thickness at distance \(s\le3\delta\) is bounded by \(s^2+o(1)\) by the unduloid or sphere comparison, including the \(O(\tau)\) displacement. Thus one has the thin-zone bounds \(h\le10\delta^2, |h_z|\le1, |h_{zz}|\le5\). The constants \(C_0,c_0\) of the modified admissible class can now be fixed independently of \(C_1\).

## 5. Stokes estimates and closing the construction

For clarity we give the changes to the proofs in [B, §5]. They yield
\[
 \|\mathcal T(\Sigma)\|_Y\le C_1,\qquad
 \|\mathcal T(\Sigma_1)-\mathcal T(\Sigma_2)\|_Y
 \le C_2\,{\rm dist}_{\mathcal A}(\Sigma_1,\Sigma_2),
 \tag{10}
\]
uniformly for small \(\varepsilon\). Constants are allowed to depend on \(N,C_0,c_0,\delta\). Use one global Stokes field. Solving separately in disconnected collar pieces would leave pressure constants undetermined.

* In Lemma 5.1 take thin slices on the film and within \(\delta\) of any center. In the outer stream function replace the radial cutoff depths \(\delta^2/20,\delta^2/40\) by \(c_N\delta^2/2,c_N\delta^2/4\), using a common lower wall distance \(c_N\delta^2\) on the intervening regions including the nose. The outer field still vanishes near all these interface portions and has the same stream-function value \(\psi_\infty\) there. On the transition zones the thickness is bounded below independently of \(\varepsilon\). All terms in the composite residual are local derivatives, since the composite pressure integral enters the equations only through its gradient. Each slab of ten thicknesses centered in the thin set lies where \(\chi_{\rm lub}=1\) by the thin-zone bounds and small \(\delta\). On that slab (5.8)–(5.9) have exactly the same variables and scaled bounds. The changes of \(d,e_{\rm dec}\) on a slab are controlled as in [B], since \(\sigma\le1/2\). For the reverse comparison of a sampling interval with thickness slabs, use the lower bound \(h\ge c_0 d^2\) and a bounded number of slabs as in §5.
* In (5.10) use \(m=1/h\) on the film and within \(3\delta/2\) of any center, interpolating to zero at distance \(2\delta\). Keep the same forward-end transition and set \(\ell=h\) on the film and within \(2\delta\) of a center, \(\ell=1\) elsewhere. Then (5.11) holds. The proof of Lemma 5.2 uses the union of all the thin sets enlarged to \(3\delta\), with the same trace absorption \(400\delta^2\). The remaining bounded regions are the \(N\) truncated unduloid domains and one nose domain. Each meets the no-slip wall on a fixed open piece and is a small \(C^1\) perturbation of a fixed Lipschitz domain, using \(z_p\) and radial rescaling on each collar. Apply the bounded-domain Korn and trace estimates on each separately with its own constant value of \(\omega\). All cutoff derivatives from \(2\delta\) to \(3\delta\) are on these regions. Summing does not compare weights on different regions. The forward-end Korn argument is unchanged.
* The zero-flux correction to the weighted test field in Lemma 5.3 uses only (5.11), radial Poincaré, and zero flux across each cross-section. The liquid is still connected with annular sections up to the nose, followed by disks. Thus the same proof gives (5.16), with \(\beta_0\) chosen small for the preceding Korn constants. The unweighted data integrals are bounded by the sum of finitely many integrals on the bounded regions, plus the single exponential film integral. For localization with \(d_0<\delta/2\), the integral of \(m\) between the observation point and the edge of its own thin neighborhood in either available direction is at least \(c/d_0\). Indeed integrate \(c/(\varepsilon^2+s^2)\) in distance \(s\) to the center up to \(3\delta/2\), passing through zero if necessary. On the film side use \(c/\varepsilon^2\). For a point behind the front this gives also a factor \(\exp(-c(z_{\rm front}-z)/\varepsilon^2)\) in the weight outside that neighborhood. These factors handle *all* other neighborhoods by the unweighted bound. Within the local neighborhood the argument after (5.16) applies verbatim, with the film exponent replaced by \(\sigma\) only at the front. Equivalently \(d\le 2d_0\) unless the integrated distance is at least \(c/d_0\), and for \(d\le2d_0\) the measure after changing variable \(d\tau_z=m\,dz\) has the same bound \(C d_0^4 e_{\rm dec}^2\,d\tau_z\) before multiplication by the squared weight. Half the exponential weight absorbs variation of \(e_{\rm dec}\) for small \(\varepsilon\).
* Lemma 5.4a and the scaled estimate (5.20) are local. The intervening compact regions admit a fixed finite covering by the patches of Lemma 5.4 after reducing their radius according to \(c_N\delta^2\), the minimal reference bubble radius, and the fixed collar geometries. Pressure is normalized once at the unique film end. On the other regions only its gradient is needed. This proves the bound part of Proposition 5.5 by (2.24), including the unchanged evenness argument at the axis.
* For the Lipschitz part of Proposition 5.5 use (5.22) on the entire graph portion, with the new \(z_p\) for each of the two profiles, then use precisely the original cap interpolation. Each total axial shift and its derivatives on intervening regions have differences \(O(\mu)\), \(\mu={\rm dist}_{\mathcal A}(\Sigma_1,\Sigma_2)\), since all \(L_j\) are smooth with bounded derivatives. The axial change is a rigid translation on every thin slab and the map preserves both \(\xi\) and \((1-r)/h\) on the full lubrication support. In particular no third profile derivative is evaluated at a shifted argument. The rescaled map on each thin slab has the same form as after (5.25), with \(\|h_2/h_1-1\|_{C^{3,\gamma}_{\rm sc}}\le C\mu\) by (2.21). Elsewhere its difference from the identity has ordinary \(C^{3,\gamma}\) norm \(O(\mu)\). The Piola transform (5.23) is therefore a single global divergence-preserving pullback, and the estimates for (5.24)–(5.25) hold on all slabs with the same factor \(C\mu\). The pressure commutator uses only the gradient. Applying the preceding linear estimates to these data proves (10). As in [B], only small \(\mu\) needs this argument.

Now fix \(C_1,C_2\) in (10) and take \(\varepsilon\) small. By §4 the map \(\mathcal T\circ\mathcal S\) is a contraction of the closed \(Y\)-ball of radius \(C_1\) with factor \(O(\varepsilon)\). Its fixed point satisfies the exact stress balance by (2.22)–(2.24), since the remainder vanishes at the film end. The smoothness bootstrap of [B, §6.2] uses only the local graph slabs, bounded intervening patches, and one polar patch. Reduce the fixed patch radii as above and take the maximum of the finitely many initial constants. Its small absorption condition and decay argument at the single trailing film are unchanged. Section 6.3 then gives the required embedded surface, velocity, pressure, and limits. In particular the no-slip wall, flux and far Poiseuille amplitude have not changed in the construction.

To check the collar count, the compact unduloid comparisons converge in \(C^2\). Each unduloid has one strict nondegenerate radius minimum between its two maxima by (3.18), so exactly one persists on the trimmed interval. Near either end outside the inner pieces, the derivative of the reference thickness has magnitude at least \(c d\) and the same sign as the signed distance to that end. Equation (5) preserves the sign. In each neck the physical second derivative stays positive by the strict incoming curvature bound, and the prescribed central slope vanishes. The front is increasing to the right and all the way down the film by the companion monotonicity proof, replacing its tail exponent \(1/2\) by \(\sigma\) and using \(\alpha\) near \(A_N\). The localized estimate (5.16) was just verified for these geometries. The sphere-to-axis sign argument in that proof applies without change. This excludes extra collars.

Finally, continuity along the constructed branch can also be seen by compactness at any fixed positive \(\varepsilon\) in the small interval. If \(\varepsilon_m\to\varepsilon\), the \(Y\)-bounds give subsequential locally uniform convergence of the forcings, with the same ball bound at the limit by pointwise passage in the Hölder quotients. The profile bounds in the fixed charts give local \(C^3\) convergence along a further subsequence, including at the moving join points. The inner norms, phase conditions and matching equations pass to the limit, with integrals at the film controlled by common exponential decay. The limit therefore equals \(\mathcal S\) of the limiting forcing by uniqueness in the indicated balls. On compact sets the uniform local Stokes estimates give convergence in \(C^2\) for velocity and \(C^1\) for pressure in converging charts after taking a further subsequence. For pressure values use the common trailing decay estimate, then integrate the gradient on compact connected portions. The correction fields retain the finite energy bound and both end estimates, so the limit solves the same unique linear problem by Lemma 5.3. Passing to (2.24) gives the fixed point at \(\varepsilon\). Uniqueness removes the subsequences. This argument gives continuity of the selected solutions, with no uniqueness claim in the full class.

Since \(p=p_*+O(\varepsilon^{1/3})\), the thickness and collar limits follow. In particular for each prescribed finite number of branches, taking the minimum of their thresholds and using distinct \(A_j\) gives simultaneous distinct solutions at every sufficiently small capillary number. No uniform assertion for \(N\) growing with \(\varepsilon^{-1}\) is used or proved.
