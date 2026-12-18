# Transport solvers and validation

Choose **Project settings > Discretization > Solver**. The selection is saved with the project and used by the shared desktop/web execution path, including fitting objectives, parameter sweeps, Monte Carlo and custom scenario batches. Existing projects default to implicit Euler.

## Implicit Euler

The original backward-Euler solver remains the default. Its existing non-degrading numerical results are covered by the original regression fixtures. The solver comparison also exposed and corrected the omitted dissolved decay in non-sorbing runs, the missing time-step factor in equilibrium-sorbed decay, and the kinetic-decay rate used for mass bookkeeping. Previously saved degradation simulations should be rerun. Spatial discretization uses upwind advection and centered dispersion, a flux (Danckwerts) inlet, and zero dispersive flux at the finite column outlet.

## Crank-Nicolson

Crank-Nicolson applies the trapezoidal rule in time to transport, mobile/immobile exchange, kinetic sorption and degradation. Equilibrium sorption enters the stored mass, including nonlinear and hysteretic isotherms. The same spatial flux discretization is used. Inlet tubing, column, outlet tubing and the mixing vessel are solved as one coupled chain; either tube and the vessel can be bypassed. Flow interruptions and scenario parameter changes use the existing event schedule. Nonlinear equations use Newton iteration and a local elimination of immobile/kinetic states.

For a smooth solution with fixed coefficients, temporal error is second order. Upwind spatial error remains first order. Abrupt pulses, coefficient switches and flow interruptions limit the observed order unless their timing is resolved. Crank-Nicolson is not positivity preserving for arbitrary time steps: sharp fronts can oscillate. Reduce the time step for such fronts or stiff reaction rates. A reactive Newton solve that cannot converge reports an error instead of silently clipping a materially negative solution.

## Basic analytical ADE

The analytical reference is the **Ogata-Banks** solution of

```
dC/dt = D d2C/dx2 - v dC/dx
C(x,0) = 0, C(0,t) = C0, C(infinity,t) = 0
C(x,t)/C0 = 0.5 [erfc((x-vt)/(2 sqrt(Dt)))
                + exp(vx/D) erfc((x+vt)/(2 sqrt(Dt)))]
```

Here `v = Q/(A*water content)` and `D = molecular diffusion + v*dispersivity`. The second term is evaluated in a scaled form to avoid overflow. Zero dispersion uses the plug-flow limit, with the midpoint value at the discontinuity. Zero velocity with positive diffusion uses the diffusion limit. Concentration-only scenarios are represented by superposition of shifted steps, so finite pulses are supported. Values are evaluated directly at requested sample times, without numerical time stepping or a spatial transport solve.

The reference requires:

- No active sorption or degradation. An isotherm with zero sorption strength is allowed.
- Mobile-water fraction equal to one.
- Constant transport coefficients; scenarios may change inlet concentration only.
- **No flow interruptions.**
- Both tubes disabled and mixing-vessel volume zero.

These restrictions apply equally in normal simulations, optimization and batch runs. Unsupported configurations are reported explicitly. Optimizers must stay within these admissible parameters; for example, optimizing dispersion or flow is supported, while introducing nonzero sorption/degradation is not.

### Boundary conditions matter

The classical reference is semi-infinite with a prescribed inlet concentration. The numerical solvers retain the application's finite-domain flux inlet and zero-gradient outlet. Therefore, differences at low Peclet number may be boundary effects rather than solver error. High-Peclet, direct-outlet, conservative cases are useful approximate comparisons. Use the same physical units and refine both space and time. Do not expect exact agreement at every Peclet number or treat the classical solution as an exact finite-column benchmark.

Finite-column mass-balance diagnostics do not apply to this analytical reference and are marked N/A in Info. Analytical results still include concentration profiles and breakthrough curves. The time step sets output sampling, and the space step sets profile sampling only.

## Analytical ADE with apparatus

This separate option preserves the basic analytical reference and adds the existing apparatus settings in series: pump -> inlet tube -> column -> outlet tube -> well-mixed effluent bottle. Enable either tube independently in **Tubing**; a zero bottle volume bypasses mixing. With both tubes off and bottle volume zero, results match the basic analytical solver exactly.

The column retains the Ogata-Banks response. Each tube uses its own length, cross-sectional area and axial dispersion coefficient, with velocity `Q / tube area`; column molecular diffusion is not added to the independently specified tube coefficient. A zero-dispersion tube produces an exact delay `tube volume / Q`. The initially clean, constant-volume bottle obeys `V dC/dt = Q (Cin - C)` with response `1 - exp(-Q t/V)` to a unit step. Bottle volume and flow use the same canonical mL and mL/hour units as the numerical solvers.

Dispersive/mixing responses are combined by causal convolution, so this complete apparatus model is **semi-analytical**. Integrated residence-time bin masses and zero-padded FFT convolution use an internal spacing of one quarter of the selected time step; requested observation times are interpolated. Pure plug-flow delays and the plug-flow/bottle response are evaluated exactly. Concentration steps/pulses retain their exact event times through superposition. No kernel tail is renormalized. Reduce the time step and compare results to establish convergence, especially for narrow peaks. The analytical tube model does not use tube cell counts. Column profiles include the inlet tube response and update at a bounded cadence and at completion; downstream tubing and the bottle affect the detector curve only.

Constant **positive flow**, conservative chemistry and fully mobile water are required. Both analytical options reject flow interruptions and scenarios that change anything other than inlet concentration. The new option participates in calibration, sweeps, batches, saved projects and solver comparisons. The same semi-infinite boundary caveat applies to each dispersive segment. It is not an exact solution of the numerical solver's finite-domain boundary problem.

Info continues to report column physical diffusion and Peclet number. The leading column temporal `Dnm` is zero, but numerical convolution and interpolation errors remain. Finite-column mass-balance diagnostics remain N/A.

## Comparing solutions

Open **Graph > Solver comparison**, then **Run solver comparison**. Each solver receives an isolated copy of the current model. Main simulation results and parameters are retained. Compatible curves and observed data share the selected time/PV and concentration units. A message explains each unavailable solver. Changing physical settings marks the comparison stale and hides its curves until rerun. Display-unit changes simply rescale them. Comparisons are session results; rerun after reopening a project. Ordinary selected-solver results remain saved with the project.

The Info tab identifies the solver that produced the saved results. The requested leading temporal diffusion estimate is `Dnm = v^2 dt/2` for implicit Euler and zero for Crank-Nicolson/the analytical reference. This does not imply that Crank-Nicolson has no numerical error: spatial upwind diffusion and higher-order temporal errors remain. Dnm is never added to the physical coefficient used by any solver.

## Verification

Regression tests check first/second-order temporal convergence against an independent exact two-cell cascade, linear retardation, mass balance with all isotherms, kinetic/immobile exchange, tubes, vessel mixing, degradation, scenarios and interruptions. They also check closed-form limits, pulse superposition, high-Peclet agreement, compatibility failures, repeated runs, fitting objectives, sensitivity/batch execution, comparisons and saved selections on native C++ and WebAssembly.

## References

- [Ogata and Banks (1961), USGS Professional Paper 411-A](https://pubs.usgs.gov/publication/pp411A), the classical ADE solution.
- [US EPA EPANET tank-mixing documentation](https://github.com/USEPA/EPANET/blob/main/manual/quality.md), the complete-mixing assumption.
- [NIST FiPy diffusion example](https://pages.nist.gov/fipy/en/stable/generated/examples.diffusion.mesh1D.html), explicit, implicit and Crank-Nicolson time integration.
