# Overview

* Hagen-Poiseuille: fully developed, stationary and laminar flow. https://de.wikipedia.org/wiki/Darcy-Weisbach-Gleichung
* Darcy-Weisbach: laminar and turbulent flow. https://de.wikipedia.org/wiki/Darcy-Weisbach-Gleichung
* Colebrook: friction factor for turbulent flow: https://de.wikipedia.org/wiki/Rohrreibungszahl
* Churchill: friction factor for laminar and turbulent flow: https://en.wikipedia.org/wiki/Darcy_friction_factor_formulae#Table_of_Approximations
* Fanning: friction factor for laminar flow: https://en.wikipedia.org/wiki/Fanning_friction_factor

# A principal Note on Airway Calculation

* The flow through airways is always _compressible_; nevertheless often incompressible calculation methods are used.
* Incompressible airway flow may assumed, if
  - The Mach number Ma of the airway flow is far below one (Ma << 1), e.g. for application of Bernoulli's theorem Ma < 0.3 must be met, and
  - the time scale for airway flow is much greater then the ratio of airway length vs Mach number.
* Following A. T. Schmitt in "Gekoppelte 1D-3D-Simulation der oszillierenden
Strömungen in einem idealisierten Bronchialbaum" both conditions are met in case of airway flow.

# The Methods en détail and their Application

## Central equation (Darcy-Weisbach)

* Used for laminar and turbulent flow regime
* <img src="https://render.githubusercontent.com/render/math?math=\Delta p = f \cdot \frac{L}{D} \cdot \varrho \cdot \frac{w^2}{2}">, where:
* Delta p : pressure difference (pressure unti like Pascal)
* f : friction factor (dimensionless)
* L : length of the pipe/length of the pipe part where Delta p is measured (length unit like meter)
* D : diameter of the pipe (length unit like meter), !!! The diameter will change, if you use a Venturi pipe for measuring
* <img src="https://render.githubusercontent.com/render/math?math=\varrho"> : density of the fluid (density unit like kilograms per cubic meter)
* w : velocity of the fluid (velocity unit like meters per second)

## Reynolds number

* Fundamental property which describes the character of the flow, i.e. if it is laminar or turbulent or in the transition between them

### Friction factor
* Different approaches, 
* Many methods are applicable for only one fluid regime, either laminar or turbulent
* Calculation methods for both fluid regimes exist
* Usually the friction factor depends on the _Reynols number_ and the _pipe roughness_, as the Moody chart shows: https://en.wikipedia.org/wiki/Moody_chart

## Calculation of velocity from pressure difference

* Problem: The friction factor needs the Reynolds number whose formula uses the velocity - the property that is to be calculated.
* Transforming the Darcy-Weisbach equation to  <img src="https://render.githubusercontent.com/render/math?math=f \cdot w^2  = 2 \cdot \Delta p \cdot\frac{D}{L\varrho}">, all terms depending on the velocity w are on the left hand side. If f has a sufficiently simple formula, w can be calculated. In fact this can be done for the implicit Colebrook equation: With <img src="https://render.githubusercontent.com/render/math?math=a^2= 2 \cdot \Delta p \cdot\frac{D}{L\varrho}"> one has <img src="https://render.githubusercontent.com/render/math?math=w\cdot\sqrt{f} = a">. Then <img src="https://render.githubusercontent.com/render/math?math=Re\cdot\sqrt{f} = a\cdot\varrho D /\eta "> and putting this into the Colebrook equation this yields ![w=-2a\log_{10}(\frac{k}{3.7 D}+ \frac{2.51\cdot\eta}{a\cdot\varrho\cdot D})](https://render.githubusercontent.com/render/math?math=w%3D-2a%5Clog_%7B10%7D(%5Cfrac%7Bk%7D%7B3.7%20D%7D%2B%20%5Cfrac%7B2.51%5Ccdot%5Ceta%7D%7Ba%5Ccdot%5Cvarrho%5Ccdot%20D%7D))
* Most formulas of f are valid either for laminar or turbulent flow. Thus a after calculating w the Reynolds number must be checked to validate the application of the formula for the friction factor f.
