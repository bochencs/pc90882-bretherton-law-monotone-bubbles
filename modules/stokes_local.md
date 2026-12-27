# Local linear Stokes estimate used in independent.md

We give an alternative justification of estimate (17), so its use does not require a particular version of the Agmon–Douglis–Nirenberg estimates. The argument uses scalar Schauder estimates, the elementary energy regularity argument for the flat homogeneous problem, the divergence right inverse, and the standard Hölder extension of boundary jets. It proves the a priori estimate. The smooth approximation in §4.2 of independent.md then supplies its application to the variational solution.

Write \(0<\gamma<1\), and use (17) of independent.md with the data denoted by \(B,\Phi,g_0,g_1\). For the flat patch take the upper half-ball, with coordinates \((x',z)\) and \(z>0\). Change the signs of the boundary data as needed to take the normal \(e_z\). Constants are uniform on nested patches of fixed positive relative separation.

## Slip boundary

The data at \(z=0\) are \(v_3=g_0,\ \partial_z v_a+\partial_a v_3=g_{1a}\), \(a=1,2\). Choose a lifting \(v^0,p^0\) with \(C^{2,\gamma},C^{1,\gamma}\) norms bounded by the data norms in (17), prescribing these normal jets on the flat boundary:
\[
 \begin{split}
 v_3^0&=g_0,\quad \partial_z v_3^0=0,\qquad
 v_a^0=0,\quad \partial_z v_a^0=b_a=g_{1a}-\partial_a g_0,\quad
 \partial_z^2 v_a^0=0,\\
 \partial_z^2 v_3^0&=b_3=\partial_z\Phi-\operatorname{div}' b',
 \qquad p^0=0,\qquad
 \partial_z p^0=B_3+\Delta' g_0+b_3 .
 \end{split}
\]
Here \(b'=(b_1,b_2)\). These are ordinary Hölder jets of orders \(2,\gamma\) and \(1,\gamma\). The extension follows from the Whitney extension theorem for \(C^{k,\gamma}\), prescribing tangential derivatives of each indicated trace up to the remaining order. Their compatibility on the plane is exactly Taylor's estimate for each trace. One can cut the data off outside a smaller disk.

For \(u=v-v^0,\ q=p-p^0\) the remaining normal datum is zero and \(\partial_z u_a=0\). The new divergence \(\Phi-\operatorname{div}v^0\) has vanishing normal derivative at the boundary, and the new forcing \(B+\Delta v^0-\nabla p^0\) has vanishing third component there. Reflect \(u_1,u_2,q\) evenly, \(u_3\) oddly. The distributional Stokes equations hold across the plane since velocity has continuous first derivatives and pressure is continuous. The reflected divergence is \(C^{1,\gamma}\) and forcing \(C^\gamma\). Call them \(\Phi_*,B_*\). The equation \(\Delta(q-\Phi_*)=\operatorname{div}B_*\) and the interior scalar divergence-form Schauder estimate control \(q\) in \(C^{1,\gamma}\). Then \(-\Delta u=B_*-\nabla q\) gives the required velocity estimate by scalar Schauder. Only the \(L^2\) norms of the fields and the norms of the data are needed.

## Dirichlet boundary

On a slightly smaller half-ball take a whole-space particular solution \(v^0,p^0\). To construct it, extend \(B,\Phi\) to compactly supported whole-space data of classes \(C^\gamma,C^{1,\gamma}\) with bounded norms, equal to the original data on that half-ball. A bounded reflection extension of order one uses \(3a(x',-z)-2a(x',-2z)\) for \(z<0\) followed by cutoff, with the original function first localized inside the larger half-ball. Put \(N(x)=1/(4\pi|x|),\ Q(x)=-|x|/(8\pi)\), so \(-\Delta N=\delta_0,\ -\Delta Q=N\). With repeated spatial indices summed, set
\[
 p^0=\Phi-\partial_j N* B_j,\qquad
 v_i^0=N* B_i-\partial_i N*\Phi+\partial_i\partial_j Q* B_j .
\]
These have the prescribed divergence and solve momentum by direct differentiation. The kernels appearing here are locally integrable, giving the local sup bounds from the fixed support. The two scalar interior estimates used above then give the \(C^{2,\gamma},C^{1,\gamma}\) bounds.

Choose a compactly supported \(C^{2,\gamma}\) function \(a\) on the plane agreeing with \(g_0-v^0\) on a smaller disk by multiplying by a smooth cutoff. Let \(h\) be its componentwise harmonic Poisson extension, \(D=\operatorname{div}h\), and put
\[
 F(x',z)=-\int_z^\infty D(x',u)\,du,\qquad
 v^1=h-z\nabla F,\qquad p^1=-2D .
\]
Since \(D\) is harmonic and decays together with its derivatives at infinity, \(F\) is harmonic, \(F_z=D\), and this gives a divergence-free homogeneous Stokes solution with trace \(a\). In detail, \(\Delta(z\nabla F)=2\nabla D\), which fixes the pressure sign.

Here \(\|h\|_{C^{2,\gamma}}\le C\|a\|_{C^{2,\gamma}}\) locally up to the plane by scalar boundary Schauder estimates, with the sup norm bounded by the Poisson formula. For \(0<z\le1\), \(|\nabla^j D|\le C\|a\|_{C^{2,\gamma}} z^{1+\gamma-j}\) for \(j\ge2\) by interior estimates applied after subtracting the first-order Taylor polynomial. For \(z\ge1\) the Poisson kernel gives \(O(z^{-3-j})\) by fixed support. Consequently \(\nabla F,\nabla^2 F\) are bounded, \(\nabla^3 F=O(z^{\gamma-1})\) and \(\nabla^4 F=O(z^{\gamma-2})\) near the plane, with the same dependence on the datum. This gives \(z\nabla F\in C^{2,\gamma}\) with the required bound. Indeed its second derivatives are bounded with gradient \(O(z^{\gamma-1})\). For two points closer together than half their height, integrate along the connecting segment. Otherwise first raise both to height at least their separation and use the integrability of \(z^{\gamma-1}\). This proves the Hölder estimate to the boundary.

The remaining field solves homogeneous Stokes with zero Dirichlet trace on a flat half-ball. Its \(C^{2,\gamma},C^{1,\gamma}\) norms on nested smaller half-balls are bounded by its \(L^2\) velocity and pressure norms. For clarity, the first local \(H^1\) estimate for velocity follows by testing with \(\eta^2 v\). The pressure term is \(2\int\eta p\,\nabla\eta\cdot v\), controlled by the two \(L^2\) norms. Next apply a tangential difference quotient and use its pressure modulo the mean on each half-ball, controlled in \(L^2\) by the gradient of the velocity quotient using the zero-trace divergence lift. The mean itself is controlled by subtracting a smooth interior average and transferring the difference to the test bump. Testing the quotient equation by its velocity times \(\eta^2\), as above, gives on radii \(r<R\) in a fixed compact range
\[
 \|\nabla v_b\|_{2,r}^2
  \le \theta\|\nabla v_b\|_{2,R}^2+
    C_\theta (R-r)^{-2}\big(\|v_b\|_{2,R}^2+\|p\|_{2,\rm outer}^2\big).
\]
Here \(b\) denotes the step, \(\theta>0\) is arbitrary, and the quotient velocity norm on the right is bounded by the preceding \(H^1\) estimate on a larger patch. Iterate on dyadic gaps with \(\theta<1/4\), first for fixed small \(b\), then send \(b\) to zero. Repeating gives every tangential derivative on smaller patches. Use \(\partial_z v_3=-\operatorname{div}'v'\), \(\partial_z p=\Delta v_3\), and \(\partial_z^2 v_a=\partial_a p-\Delta'v_a\) successively for the normal derivatives, where \(v'=(v_1,v_2)\). Sobolev embedding gives the claimed bound. This completes the Dirichlet case.

## Curved patches

For a \(C^{3,\gamma}\) graph rotate to its tangent plane, flatten by vertical translation and dilate by a small fixed radius. Use the original Cartesian components. On the resulting unit patch the principal coefficients differ by \(O(\rho)\) in \(C^{2,\gamma}\) from the flat ones, with \(\rho\) the dilation radius and constants depending only on the initial chart bounds. Indeed the original slope vanishes at the center and each scaled derivative of the slope supplies a power of \(\rho\). The first-order coefficients of the transformed Laplacian are bounded in \(C^\gamma\). Use the scaled pressure \(\rho p\). For boundary data use two independent components of the tangential stress projection, and the scalar normal velocity.

Apply the flat estimates to fields compactly supported up to the flat face on this patch. The errors of the principal momentum terms in \(C^\gamma\), the divergence term in \(C^{1,\gamma}\), the normal velocity in \(C^{2,\gamma}\), and the shear condition in \(C^{1,\gamma}\) are all bounded by
\(C\rho(\|v\|_{2,\gamma}+\|p\|_{1,\gamma})\)
in scaled variables. The remaining terms cost at most \(C(\|v\|_{1,\gamma}+\|p\|_{0,\gamma})\). For a field supported in the inner half-patch the full norm is controlled by the flat estimate on a slightly larger half-patch, including pairs crossing the support boundary by zero extension. Choose \(\rho\) small to absorb the first error. This estimate works with cutoffs inside that half-patch without further changes to the absorption coefficient.

For general fields use cutoffs between nested radii in that fixed half-patch. The commutators contain at most first derivatives of velocity and undifferentiated pressure in the \(C^\gamma\) equation, at most undifferentiated velocity in the \(C^{1,\gamma}\) divergence and shear data, and no additional normal datum. Hence only the two lower norms just stated enter, multiplied by fixed powers of the inverse gap. Interpolate the lower norms between \(L^2\) and the target norms on the larger patch. This yields an arbitrarily small multiple of the larger target norms plus the data and \(L^2\) norms multiplied by a fixed power of the inverse gap. Dyadic iteration, with the small factor below the reciprocal growth of that power, gives (17). A finite covering applies on the larger normalized patches of independent.md. Only smooth solutions are needed for this a priori argument, and the constants depend on the indicated chart bounds and the fixed separation from artificial boundaries.
