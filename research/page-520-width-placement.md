# A width-average test for the page 520 comparison

For a number field \(F\), fix one admissible smoothing sequence \(U\) on its idele class group \(C_F\). Write \(H_t(\varphi)\) for the Haar integral of the smoothed geometric diagonal at half-width \(t>0\), Sobolev order three, and twist \(1/2\). For a compact Bruhat test vanishing on the norm-one classes, this integral is the negative of the corresponding quotient convolution trace. Use the projective nuclear representatives at both widths.

The remaining geometric question can be stated at **one fixed cap**, for instance \(R=1/4\). Does
\[
 \int_0^R \bigl(H_t(\varphi)-H_{1/2}(\varphi)\bigr)\,dt=0
\]
hold for every admissible test satisfying \(\varphi(g^{-1})=\varphi(g)\)? The point \(t=0\) has measure zero. This area is `placedHaarArea`. Its vanishing is a hypothesis in `exteriorZeroSum_of_placedHaarArea`. Issue #5571 remains open.

## Why one cap suffices

The inversion-odd part of an admissible test gives an exterior sum of zero at every width. The completed functional equation pairs a character with its inverse and a centered zero \(p=\rho-1/2\) with \(-p\). The multiplicities agree and the Mellin values negate each other. The order-two Ramanujan decomposition reconstructs the test as its even and odd components. The scalar observable therefore depends only on the even component. [Inversion and summation](../RiemannMasullo/Ch12_TraceGeometric/Sec5_WidthInversion.lean)

Place a zero's contribution at its radius \(r=|\Re\rho-1/2|\). Its term occurs in the exterior sum at every positive width \(t\le r\). Integration up to \(R\) assigns it the weight \(\min(r,R)\). Absolute summability justifies the interchange; strip-edge multiplicities affect only a countable set of widths. Masullo's translated-test uniqueness argument recovers each weight if the area vanishes for all even tests. Every off-line label has positive weight. [Placement and return to the geometric area](../RiemannMasullo/Ch12_TraceGeometric/Sec5_WidthPlacement.lean)

## Where the curve calculation enters

Write \(P_t\) for geometric projection, \(Q_t=1-P_t\), \(i:X_\gamma\to X_t\) for width inclusion, and \(C_t\) for ambient convolution. The change in geometric kernel acts on a finite source cell \(V\) by \(C_t P_t i Q_\gamma 1_V\). Both its input and its output may be addressed by pairs of curve indices. Averaging the output on the same cell computes the smoothing-square numerator under product integrability. The shared finite packet retains the unresolved function while each accounted row changes the array by one separated product. [Cell update](../RiemannMasullo/Ch12_TraceGeometric/Sec5_WidthCurveCells.lean) · [Orbital square](../RiemannMasullo/Ch12_TraceGeometric/Sec5_WidthOrbitalResponse.lean) · [Relative-translation trace limit](../RiemannMasullo/Ch12_TraceGeometric/Sec5_WidthSquareLimit.lean)
