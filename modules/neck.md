# The complete neck recurrence for PC-90882

This note resolves the ODE questions in Beyond 2. It gives a unique global neck at every step from the Bretherton data, excludes every matched neck dipping to or below the film, proves an exact nondegeneracy identity, and establishes the stated growth laws. It does not assume that the Stokes free boundary admits such a decomposition.

Theorem 5 of Physics Commons issue 7972 (commit 0b316d4faa5c7a158d19a94d7e854ffc771f4dfc, pc-90882/proof.md) gives existence and the leading growth laws for a chain starting in \(Q\ge4,\ Q/A\ge6\). Its Theorem 4 includes subunit necks for other data. The incoming Bretherton data lie outside that cone. Lemma 3.2 of issue 6921 (commit 3439fc59975159c2fc636335fbd2fa3e770e1ddb, pc-90720/PROOF.md) proves local nondegeneracy under extra lower bounds. We work on the entire region \(A>0,\ Q>A\), including the initial data, and need no numerical enclosure. We give a self-contained asymptotic argument with the first lower-order corrections.

## Incoming parabolas

Write \(f(y)=(y-1)/y^3\) for \(y>0\). Fix \(A>0,\ B=Q/A>1\).

**Theorem.** Up to translation there is exactly one positive solution on the line of
\[
 H'''=f(H),\qquad
 \lim_{x\to-\infty}H''=A,\qquad
 \lim_{x\to-\infty}\left(HH''-\tfrac12 H'^2\right)=Q .
\]
After a translation it satisfies, for all real \(x\),
\[
 H(x)=P(x)+\frac12\int_{-\infty}^x(x-t)^2 f(H(t))\,dt,\qquad
 P(x)=\tfrac12 Ax^2+B.                                            \tag{1}
\]
In particular \(H>P\), \(H''>A\), and its unique minimum \(M\) exceeds \(B\). At the minimum let \(a=H''\). The map \((A,Q)\mapsto(M,a)\) is smooth and injective, and at every such neck
\[
 \det\frac{\partial(A_\pm,Q_\pm)}{\partial(M,a)}=-a .              \tag{2}
\]
Here \(A_\pm,Q_\pm\) denote the corresponding end limits. The map from incoming to outgoing data has Jacobian determinant one.

**Proof.** A solution with the prescribed incoming curvature must have \(H(x)\sim Ax^2/2\) as \(x\to-\infty\), by integrating twice. Hence \(f(H)=O(|x|^{-4})\) there. Integration gives
\[
 H(x)=\tfrac12 A(x-c)^2+B'+O(|x|^{-1})
\]
with errors \(O(|x|^{-2})\) and \(O(|x|^{-3})\) after one and two derivatives. The incoming second limit equals \(AB'\), so \(B'=B\). Translation removes \(c\), giving (1).

On \(x\le-R\), solve (1) for \(H-P\) in the sup norm ball of radius one. There \(f(P+w)=O(|x|^{-4})\) and \(f'(P+w)=O(|x|^{-6})\) uniformly on that ball. The operator has image of norm \(O(R^{-1})\) and Lipschitz constant \(O(R^{-3})\). Take \(R\) large. Any incoming solution belongs to this ball on a sufficiently short left tail, so the contraction and ordinary initial-value uniqueness give uniqueness. On the maximal continuation where \(H>1\), (1) gives \(H>P\) and \(H''>A\). Since \(P\ge B>1\) and \(f\) is bounded on \([1,\infty)\), continuation is global. The derivative is strictly increasing from negative to positive infinity. This also excludes subunit excursions without assuming convexity in advance. The same integrability at \(+\infty\) gives a second asymptotic parabola with parameters \(A_+,B_+=Q_+/A_+,c_+\).

For clarity, on compact parameter neighborhoods the left-tail contraction is smooth in \(A,B\). Each derivative of its kernel in a parameter differentiating \(P\) contributes growth at most quadratic, compensated by another derivative of \(f\). The resulting integrands still have order \(O(|t|^{-4})\) before the kernel factor. Smooth dependence follows by the Banach implicit function theorem, then finite-interval ODE dependence and the simple zero of \(H'\). In turn a neighborhood of these minimum data has quadratic lower bounds at both ends. To see this, start far enough on the negative side where the slope is negative of order \(|x|\) and curvature is close to \(A\). Retaining curvature at least \(A/2\) on further backward continuation gives \(H(t)\ge c_0 t^2\) there, so the curvature loss is at most \(C|x|^{-3}<A/4\). These strict inequalities persist nearby. Forward continuation uses increasing curvature. This proves an open neighborhood of neck data with smooth finite-interval dependence and uniform quadratic lower bounds.

At either end, any first variation \(v\) satisfies \(v'''=f'(H)v\) with \(f'(H)=O(|x|^{-6})\). Integrate from a fixed finite point and divide by \(1+x^2\). Gronwall's inequality with integrable coefficient \(C(1+t^2)|f'(H(t))|\) gives \(v=O(1+x^2)\). Higher variations satisfy the same equation with an additional \(O(|x|^{-4})\) forcing by induction. Thus the end parabolas are smooth in the minimum data and the errors above hold after parameter differentiation. This follows by the integrable moments through order two of the differentiated forcing.

Center the neck at its minimum. The three columns of jets of \(\partial_M H,\partial_a H,H'\) have constant determinant by the trace-zero first-order variational system. At zero the determinant is
\[
 \det\begin{pmatrix}1&0&0\\0&0&a\\0&1&f(M)\end{pmatrix}=-a.
\]
At either end the jet of the parabola \(\tfrac12 A_\pm (x-c_\pm)^2+B_\pm\) has derivative determinant \(-A_\pm\) in the ordered parameters \((A_\pm,B_\pm,c_\pm)\). The third variation is translation, with derivatives \((0,0,-1)\) in these parameters. The jet errors by rows are \(O(|x|^{-1}),O(|x|^{-2}),O(|x|^{-3})\). Each corresponding cofactor is at most \(O(1),O(|x|),O(|x|^2)\), so the error in the determinant tends to zero. The limiting determinant is consequently
\(A_\pm\det\partial(A_\pm,B_\pm)/\partial(M,a)=\det\partial(A_\pm,Q_\pm)/\partial(M,a)\).
This proves (2). Initial-value uniqueness identifies the incoming parameters of any given minimum data. The asserted Jacobian of the end-to-end map follows by division. \(\square\)

## Global recurrence

The initial increasing Bretherton solution \(H_1\) of the question gives
\[
 A_0=\int_{\mathbb R} f(H_1)\,dx=\kappa,\qquad
 Q_0=\int_{\mathbb R} H_1 f(H_1)\,dx=\kappa\beta .
\]
These identities follow by integration of \(H_1'''\) and of
\((H_1 H_1''-\tfrac12 H_1'^2)'=H_1 f(H_1)\).
The exponential tail at \(-\infty\) and quadratic lower growth at \(+\infty\) give integrability. Thus \(Q_0>A_0>0\) directly from \(H_1>1\).

For each incoming pair \((A,Q)\), use the theorem and write
\[
 \Delta A=A_+-A=\int_{\mathbb R} f(H)\,dx,\qquad
 \Delta Q=Q_+-Q=\int_{\mathbb R} H f(H)\,dx.                       \tag{3}
\]
Both are positive and \(\Delta Q>B\Delta A\). Indeed
\(Q_+-M A_+=\int_{x_{\min}}^\infty (H-M)f(H)\,dx>0\).
Thus \(B_+>M>B>1\), and the iteration continues uniquely forever, with all \(A_j,Q_j,B_j\) strictly increasing. This proves the existence, uniqueness and subunit exclusion requested for the ODE recurrence. Every finite system of successive incoming matching equations has invertible derivative in the minimum data. Its matrix is lower block triangular with diagonal determinants \(-a_j\).

## Growth and the first corrections

These statements hold from any \(A_0>0,\ B_0>1\). Set \(b=1/B=A/Q,\ \eta=Q^{-3/2}\), \(x=\sqrt{2B/A}\,s\), and write \(H(x)=B\,Y(s)\) in the normalization (1). Then
\[
 1+s^2\le Y(s)\le(1+C\eta)(1+s^2).
\]
Indeed substitution in (1) bounds \(Y(s)-(1+s^2)\) by
\(\sqrt2\,\eta\int_{-\infty}^s(s-v)^2(1+v^2)^{-2}\,dv\le C\eta(1+s^2)\).
It follows from (3), with \(c=\pi/\sqrt2\), that
\[
 \frac{\Delta A}{A}=c\eta\left(1-\frac34 b+O(\eta)\right),\qquad
 \frac{\Delta Q}{Q}=2c\eta\left(1-\frac12 b+O(\eta)\right).          \tag{4}
\]
For example \(\Delta A/A=\sqrt2\,\eta\int(Y^{-2}-bY^{-3})\,ds\), and the corresponding expression for \(\Delta Q/Q\) uses \(Y^{-1}-bY^{-2}\). The integrals of \((1+s^2)^{-k}\) at \(k=1,2,3\) are \(\pi,\pi/2,3\pi/8\). All errors are uniform since \(0<b<1\).

The two-sided bounds on \(Y\) and \(b\le1/B_0<1\) first give \(c_1\eta\le\Delta Q/Q\le c_2\eta\) with \(c_1>0\), by the exact integral. Thus \(Q_j^{3/2}\asymp j+1\) by taking successive differences. From (4),
\[
 \Delta\log B=c\eta(1-b/4+O(\eta)),\quad
 \Delta\log(A^2/Q)=-\tfrac12 c\eta b+O(\eta^2).                   \tag{5}
\]
The first identity implies \(B_j\ge c_3(j+1)^\gamma\) for some \(\gamma>0\). The second is now absolutely summable, giving \(A_j^2/Q_j\to R_\infty\in(0,\infty)\). Equation (4) gives \(\Delta Q^{3/2}\to3c\), where \(\Delta\) acts on the full power. Therefore
\[
 Q_N\sim q N^{2/3},\qquad A_N\sim d N^{1/3},\quad
 q=(3\pi/\sqrt2)^{2/3},\qquad d=\sqrt{qR_\infty}.
\]
In particular \(b_j\sim (d/q)j^{-1/3}\). The next terms follow by summing
\(\Delta Q^{3/2}=3c(1-b/2+O(\eta))\)
and the tail of the second equation of (5). They give
\[
 Q_N=qN^{2/3}-\frac d2 N^{1/3}+o(N^{1/3}),\qquad
 \log\frac{A_N^2}{Q_N}=\log R_\infty+\frac{d}{2q}N^{-1/3}
                      +o(N^{-1/3}) .
\]
The corrections cancel in the curvature, so \(A_N=dN^{1/3}+o(1)\). The numerical value of \(d\) is not needed here.
