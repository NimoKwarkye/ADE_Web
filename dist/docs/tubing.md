# Inlet and outlet tubing

Open **Configuration > Project settings > Tubing**. Enable either tube independently, enable both, or leave both disabled to retain the original column/vessel model. Disabling a tube retains its settings and bypasses it completely.

The calculation order is:

**pump concentration -> inlet tube -> column -> outlet tube -> mixing vessel -> detector**

Use the **internal** diameter and the wetted length of each connection. Dimensions follow the selected length unit. Each tube also has an independent effective axial dispersion coefficient (selected length squared / selected time), and a grid-cell count. Settings are saved in projects and parameter files. Old files without tubing fields load with both tubes disabled, even when imported into a workspace that previously enabled tubes.

## Model and interpretation

Each tube solves the cross-section-averaged, nonreactive one-dimensional advection-dispersion equation:

`dC/dt + u dC/dx = D d2C/dx2`, with `u = Q / A`, `A = pi d_internal^2 / 4`.

Its liquid volume is `V = A L`, and its nominal mean transit time at constant flow is `V/Q`. Tubes contain liquid only: column porosity, bulk density, sorption and degradation parameters do not apply to them. Tubes and the column start solute-free. No tube-wall sorption, reaction, flow reversal, pressure drop, or resolved radial velocity profile is modeled.

The inlet tube's outlet supplies the column boundary at every time step. The column outlet supplies the outlet tube, whose outlet supplies the existing well-mixed vessel. Setting vessel volume to zero bypasses only the vessel; it does not bypass either enabled tube. The prediction is always the concentration at the final detector location. Spatial column plots and the **Mass Balance in Column** panel still describe the column alone; column inflow mass is measured after the inlet tube.

Concentration scenarios act at the pump. Flow changes use the same volumetric discharge through every component. During a flow interruption, advection and vessel exchange stop; diffusion continues within enabled tubes with sealed ends. A tube with zero dispersion simply holds its contents while flow is stopped. Nominal transit times shown in settings use the initial pumping rate.

PV remains pumped volume relative to the **column pore-water volume**, not the total apparatus volume. Tube transit therefore produces a visible delay on the PV plot; no artificial time/PV shift is applied. Existing scenario-time and PV-coordinate conventions are retained.

## Dispersion and numerical resolution

Diameter and length determine volume and mean transit time, but do not uniquely determine spreading. **D = 0** selects advection only. A positive, user-supplied effective D includes all axial spreading being represented in that tube; it is independent of column dispersion and is held constant through flow changes. A blank-tubing tracer experiment can help estimate this value.

The implementation uses conservative finite volumes, backward Euler time stepping, upwind advection and centered diffusion. The inlet specifies total solute flux `Q Cin` (Danckwerts boundary); the outlet has zero diffusive flux. Each tube conserves stored plus discharged solute. Connecting components use the newly computed outlet concentration in the same time step, avoiding an extra whole-step buffer delay.

This first-order method also introduces numerical spreading, even when D = 0. Increase tube cells and reduce the shared time step until the predicted curve stabilizes; resolve the shortest enabled tube transit time with multiple time steps. A coarse step can mask a short tube's delay. The approximate local artificial dispersion for advection is `u dx/2 + u^2 dt/2`. This is a resolution diagnostic, not an additional physical coefficient.

## How other studies handle tubing

Extra-column effects include transit delay and band broadening from connections, detectors and vessels. Dynamic breakthrough studies sometimes characterize the blank apparatus and correct its response rather than explicitly solving every connection. See [Correction procedures for extra-column effects in dynamic column breakthrough experiments](https://www.sciencedirect.com/science/article/abs/pii/S000925090800095X). A soil-column imaging study explicitly recovered column-outlet breakthrough by deconvolving the downstream apparatus response: [Imaging and quantification of preferential solute transport in soil macropores](https://agupubs.onlinelibrary.wiley.com/doi/abs/10.1002/2014WR015351).

For developed laminar flow in a straight circular tube, the long-time Taylor-Aris approximation is `D_eff = D_m + u^2 r^2/(48 D_m)`. It requires positive molecular diffusivity and enough time for radial diffusion (transit time large relative to `r^2/D_m`); it is not a universal coefficient for short, coiled or incompletely mixed tubes. See [Taylor (1953)](https://www.damtp.cam.ac.uk/user/gold/pdfs/TaylorDiffusion53.pdf) and [Aris (1956), reprinted](https://www.sciencedirect.com/science/article/abs/pii/S1874597099800095). The app does not automatically apply this approximation or divide by a zero diffusion coefficient. Supply an appropriate effective D, or use the advection-only approximation and assess its limitations.

## Example

[NaNO3 with inlet and outlet tubes](../examples/NaNO3-with-tubes.ini) uses the earlier 4.956 mL/h case with a 20 cm long, 0.1 cm internal-diameter tube on each side and the 0.42 mL vessel. Each tube holds about 0.15708 mL and adds about 1.90 minutes of mean transit time. The tube dispersions are zero for an initial advection-only comparison; actual experimental tubing may broaden the signal further. Import through **Tools > Load Model Parameters**, then replace the example dimensions with your measured dimensions.


Crank-Nicolson is also available in Discretization. It couples tubes, column and vessel with trapezoidal time integration; the leading backward-Euler temporal diffusion estimate does not apply to it. The basic analytical ADE reference intentionally excludes tubing and vessel mixing. Choose **Analytical ADE with apparatus** for conservative, constant-positive-flow tube transport and bottle mixing through analytical responses and numerical convolution. Either tube can be disabled independently. Tube cell counts do not affect this option; refine the time step to check convolution accuracy. Neither analytical option supports flow interruptions. See [solver selection](solvers.md).
