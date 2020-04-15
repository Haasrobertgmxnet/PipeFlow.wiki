# Welcome to the PipeFlow wiki!

## General
* The program calculates physical properties of a liquid or  gas streaming through a pipe. Especially it is aimed to calculate the pressure difference from fluid velocity and vice versa.
* It may be used on the ESP 32 MCU for tranforming pressure difference coming from a sensor into fluid velocity and finally volume flow.
* It cannot be used for Arduino MCUs like AVR ATmega 328, since the code uses classes from the C++ standard library, e.g. std::function.
* The classes and namespaces defined in codelines 1 to 324 may be also used for C++ desktop applications. For this purpose the setup()- and loop()-functions have to be replaced by a main()-routine.
* The calculation methods are essentially collected in a namespace (the use of templates requires so) where the data is mainly stored in class.

## Principal approach
### Central equation (Darcy-Weisbach)
* Used for laminar and turbulent flow regime
* <img src="https://render.githubusercontent.com/render/math?math=\Delta p = f \cdot \frac{L}{D} \cdot \varrho \cdot \frac{w^2}{2}">, where:
* Delta p : pressure difference (pressure unti like Pascal)
* f : friction factor (dimensionless)
* L : length of the pipe/length of the pipe part where Delta p is measured (length unit like meter)
* D : diameter of the pipe (length unit like meter), !!! The dimeter will change, if you use a Venturi pipe for measuring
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
* Transforming the Darcy-Weisbach equation to  <img src="https://render.githubusercontent.com/render/math?math=f \cdot w^2  = 2 \cdot \Delta p \cdot\frac{D}{L\varrho}">, all terms depending on the velocity w are on the left hand side. If f has a sufficiently simple formula, w can be calculated.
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
* Formula: The implicit equation <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{\sqrt{f}}= -2 \cdot \log_{10}(\frac{k}{3.7\cdot D} \boldsymbol{plus} \frac{2.51}{(Re \sqrt{f}})"> will be solved for the friction factor f
* Link: [https://de.wikipedia.org/wiki/Rohrreibungszahl](https://de.wikipedia.org/wiki/Rohrreibungszahl)

### Churchill friction factor

* Description: Friction factor due to Churchill for laminar and turbulent flow
* In Sourcecode: __FrictionFactor < CalcMethod::Churchill>__
* Formula: <img src="https://render.githubusercontent.com/render/math?math=f=((\frac{8}{Re})^{12} + \frac{1}{(A+B)^{1.5}})^{1/12}"> where 
  - <img src="https://render.githubusercontent.com/render/math?math=A=(2.457\cdot \ln (\frac{1}{(\frac{7}{Re})^{0.9}}+ 0.27\cdot \frac{k}{D}))^{16}">
  - <img src="https://render.githubusercontent.com/render/math?math=B=(\frac{37530}{Re})^{16}">
* Link: [https://en.wikipedia.org/wiki/Darcy_friction_factor_formulae#Table_of_Approximations](https://en.wikipedia.org/wiki/Darcy_friction_factor_formulae#Table_of_Approximations)

* __FrictionFactor < CalcMethod::Churchill>__ : Friction factor due to Churchill for laminar and turbulent flow
* __PressureDifference < CalcMethod::HagenPoiseuille>__ : Pressure difference due to Hagen-Poiseuille, only for laminar, stationary and fully-developed flow
* __PressureDifference < CalcMethod::DarcyWeisbach>__ : Pressure difference due to Darcy-Weisbach for laminar and turbulent flow (if mean velocity is used for w)
* __PressureDifference < CalcMethod::Any>__ : Use of both methods (or may be further different ones) for calculating the pressure difference including distiction between laminar and turbulent flow.
* __MeanVelocity < CalcMethod::Colebrook>__ : Mean velocity due to transfored Colebrook equation, can only be used in turbulent case
* __MeanVelocity < CalcMethod::HagenPoiseuille>__ : Mean velocity due to transfored Hagen-Poiseuille equation for laminar flow
* __MeanVelocity < CalcMethod::Any>__ : Coupled formulae to cover laminar and turbulent flow


