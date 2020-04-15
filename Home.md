# Welcome to the PipeFlow wiki!

## General
* The program calculates physical properties of a liquid or  gas streaming through a pipe. Especially it is aimed to calculate the pressure difference from fluid velocity and vice versa.
* It may be used on the ESP 32 MCU for tranforming pressure difference coming from a sensor into fluid velocity and finally volume flow.
* It cannot be used for Arduino MCUs like AVR ATmega 328, since the code uses classes from the C++ standard library, e.g. std::function.
* The classes and namespaces defined in codelines 1 to 324 may be also used for C++ desktop applications. For this purpose the setup()- and loop()-functions have to be replaced by a main()-routine.
* The calculation methods are essentially collected in a namespace (the use of templates requires so) where the data is mainly stored in class.
* The following formulae are embedded LaTeX expressions. Since the '+' sign is not processed correctly it has been replaced by the '<img src="https://render.githubusercontent.com/render/math?math=\oplus">' sign, i.e. '<img src="https://render.githubusercontent.com/render/math?math=\oplus">' equals '+'.

## Principal approach

### Central equation (Darcy-Weisbach)

* Used for laminar and turbulent flow regime
* <img src="https://render.githubusercontent.com/render/math?math=\Delta p = f \cdot \frac{L}{D} \cdot \varrho \cdot \frac{w^2}{2}">, where:
* Delta p : pressure difference (pressure unti like Pascal)
* f : friction factor (dimensionless)
* L : length of the pipe/length of the pipe part where Delta p is measured (length unit like meter)
* D : diameter of the pipe (length unit like meter), !!! The diameter will change, if you use a Venturi pipe for measuring
* <img src="https://render.githubusercontent.com/render/math?math=\varrho"> : density of the fluid (density unit like kilograms per cubic meter)
* w : velocity of the fluid (velocity unit like meters per second)

### Reynolds number
* Fundamental property which describes the character of the flow, i.e. if it is laminar or turbulent or in the transition between them

### Friction factor
* Different approaches, 
* Many methods are applicable for only one fluid regime, either laminar or turbulent
* Calculation methods for both fluid regimes exist
* Usually the friction factor depends on the _Reynols number_ and the _pipe roughness_, as the Moody chart shows: https://en.wikipedia.org/wiki/Moody_chart

### Calculation of velocity from pressure difference
* Problem: The friction factor needs the Reynolds number whose formula uses the velocity - the property that is to be calculated.
* Transforming the Darcy-Weisbach equation to  <img src="https://render.githubusercontent.com/render/math?math=f \cdot w^2  = 2 \cdot \Delta p \cdot\frac{D}{L\varrho}">, all terms depending on the velocity w are on the left hand side. If f has a sufficiently simple formula, w can be calculated. In fact this can be done for the implicit Colebrook equation: With <img src="https://render.githubusercontent.com/render/math?math=a^2= 2 \cdot \Delta p \cdot\frac{D}{L\varrho}"> one has <img src="https://render.githubusercontent.com/render/math?math=w\cdot\sqrt{f} = a">. Then <img src="https://render.githubusercontent.com/render/math?math=Re\cdot\sqrt{f} = a\cdot\varrho D /\eta "> and putting this into the Colebrook equation this yields ![w=-2a\log_{10}(\frac{k}{3.7 D}\oplus \frac{2.51\cdot\eta}{a\cdot\varrho\cdot D})](https://render.githubusercontent.com/render/math?math=w%3D-2a%5Clog_%7B10%7D(%5Cfrac%7Bk%7D%7B3.7%20D%7D%5Coplus%20%5Cfrac%7B2.51%5Ccdot%5Ceta%7D%7Ba%5Ccdot%5Cvarrho%5Ccdot%20D%7D))
* Most formulas of f are valid either for laminar or turbulent flow. Thus a after calculating w the Reynolds number must be checked to validate the application of the formula for the friction factor f.

## The basic Calculation methods:
* Hagen-Poiseuille: fully developed, stationary and laminar flow. https://de.wikipedia.org/wiki/Darcy-Weisbach-Gleichung
* Darcy-Weisbach: laminar and turbulent flow. https://de.wikipedia.org/wiki/Darcy-Weisbach-Gleichung
* Colebrook: friction factor for turbulent flow: https://de.wikipedia.org/wiki/Rohrreibungszahl
* Churchill: friction factor for laminar and turbulent flow: https://en.wikipedia.org/wiki/Darcy_friction_factor_formulae#Table_of_Approximations
* Fanning: friction factor for laminar flow: https://en.wikipedia.org/wiki/Fanning_friction_factor

## Methods in PipeFlow.ino

### Fanning friction factor

* Description: Friction factor due to Fanning for laminar flow
* In Sourcecode: __FrictionFactor < CalcMethod::Fanning>__
* Formula: <img src="https://render.githubusercontent.com/render/math?math=f=\frac{64}{Re}">
* Link: [https://en.wikipedia.org/wiki/Fanning_friction_factor](https://en.wikipedia.org/wiki/Fanning_friction_factor)

### Colebrook friction factor

* Description: Friction factor due to Colebrook for turbulent flow
* In Sourcecode: __FrictionFactor < CalcMethod::Colebrook>__
* Formula: The implicit equation ![\frac{1}{\sqrt{f}}= -2 \cdot \log_{10}(\frac{k}{3.7\cdot D} + \frac{2.51}{(Re \sqrt{f}})](https://render.githubusercontent.com/render/math?math=%5Cfrac%7B1%7D%7B%5Csqrt%7Bf%7D%7D%3D%20-2%20%5Ccdot%20%5Clog_%7B10%7D(%5Cfrac%7Bk%7D%7B3.7%5Ccdot%20D%7D%20%2B%20%5Cfrac%7B2.51%7D%7B(Re%20%5Csqrt%7Bf%7D%7D)) will be solved for the friction factor f
* Link: [https://de.wikipedia.org/wiki/Rohrreibungszahl](https://de.wikipedia.org/wiki/Rohrreibungszahl)

### Churchill friction factor

* Description: Friction factor due to Churchill for laminar and turbulent flow
* In Sourcecode: __FrictionFactor < CalcMethod::Churchill>__
* Formula: ![f=((\frac{8}{Re})^{12} + \frac{1}{(A+ B)^{1.5}})^{1/12}](https://render.githubusercontent.com/render/math?math=f%3D((%5Cfrac%7B8%7D%7BRe%7D)%5E%7B12%7D%20%5Coplus%20%5Cfrac%7B1%7D%7B(A%5Coplus%20B)%5E%7B1.5%7D%7D)%5E%7B1%2F12%7D) where 
  - ![A=(2.457\cdot \ln (\frac{1}{(\frac{7}{Re})^{0.9}}+ 0.27\cdot \frac{k}{D}))^{16}](https://render.githubusercontent.com/render/math?math=A%3D(2.457%5Ccdot%20%5Cln%20(%5Cfrac%7B1%7D%7B(%5Cfrac%7B7%7D%7BRe%7D)%5E%7B0.9%7D%7D%2B%200.27%5Ccdot%20%5Cfrac%7Bk%7D%7BD%7D))%5E%7B16%7D)
  - <img src="https://render.githubusercontent.com/render/math?math=B=(\frac{37530}{Re})^{16}">
* Link: [https://en.wikipedia.org/wiki/Darcy_friction_factor_formulae#Table_of_Approximations](https://en.wikipedia.org/wiki/Darcy_friction_factor_formulae#Table_of_Approximations)


* __PressureDifference < CalcMethod::HagenPoiseuille>__ : Pressure difference due to Hagen-Poiseuille, only for laminar, stationary and fully-developed flow
* __PressureDifference < CalcMethod::DarcyWeisbach>__ : Pressure difference due to Darcy-Weisbach for laminar and turbulent flow (if mean velocity is used for w)
* __PressureDifference < CalcMethod::Any>__ : Use of both methods (or may be further different ones) for calculating the pressure difference including distiction between laminar and turbulent flow.
* __MeanVelocity < CalcMethod::Colebrook>__ : Mean velocity due to transfored Colebrook equation, can only be used in turbulent case
* __MeanVelocity < CalcMethod::HagenPoiseuille>__ : Mean velocity due to transfored Hagen-Poiseuille equation for laminar flow
* __MeanVelocity < CalcMethod::Any>__ : Coupled formulae to cover laminar and turbulent flow

## Two example scenarios

### Scenario 1
* Given:
  - Air volume flow dV/dt
  - All necessary geometry (diameters, length, roughness(material)) of the pipe
  - Fluid data
* Unknown: Pressure difference Delta p
* How the program works:
  - The velocity w must be calculated from dV/dt by the user.
  - Calculation of the Reynolds number Re
  - If Re <= 2300 (flow is assumed to be laminar), Fanning friction factor will be used for calculating f, Darcy-Weidbach formula for Delta p (for Delta p Hagen-Poiseuille would be also possible, if its strong assumptions are fulfilled)
  - If Re > 2300 (flow is assumed to be turbulent), Churchill friction factor will be used for calculating f, Darcy-Weisbach formula for Delta p (for f Colebrook friction factor would be also possible)
* Application: Pressure difference alongside a piece of a pipe shall be calculated from volume flow measurements from a sensor shall be calculated 

### Scenario 1
* Given:
  - Pressure difference Delta p
  - All necessary geometry (diameters, length, roughness(material)) of the pipe
  - Fluid data
* Unknown: Air volume flow dV/dt
* How the program works:
  - The mean velocity is calculated from Delta p via a formula for the turbulent flow regime
  - The Reynolds number is calculated from the mean velocity.
  - If Re > 2300 (flow is assumed to be turbulent), the calculation returns this mean velocity
  - Otherwise, the velocity is calculated from Delta p via a formula for the laminar flow regime
  - If Re <= 2300 (flow is assumed to be laminar), the calculation returns this velocity
  - Otherwise, the calculation returns 0

## Software libraries for thermophysical fluid data

The calculation of the Reynolds Number and thus, also that one for friction factor and Delta p depends on the thermophysical data of the streaming gas or liquid, essentially on its viscosity. In the case of liquids, the viscosity strongly depends on the temperature. Some software libraries which provide thermophysical fluid data:
* NIST/Refprop (proprietary): [https://www.nist.gov/srd/refprop](https://www.nist.gov/srd/refprop)
* CoolProp (free): [http://www.coolprop.org](http://www.coolprop.org)
* FluiProp (proprietary): [http://www.asimptote.nl/software/fluidprop](http://www.asimptote.nl/software/fluidprop)