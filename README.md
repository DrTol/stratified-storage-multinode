# 1D Multi-Node Model for Stratified Thermal Energy Storage in Python

**Open-source Python model for one-dimensional stratified sensible thermal energy storage, using a vertical multi-node representation with charging, discharging, idle operation, ambient heat loss, and optional axial conduction.**

This repository is intended for **district heating, thermal energy storage (TES), hot-water storage tanks, stratified tank modelling, renewable heat integration, building energy systems, heat-pump systems, and reduced-order energy-system simulation**.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F2F01JB1KE)

## Overview

Thermal stratification is important in sensible hot-water storage because the vertical temperature distribution affects usable storage capacity, supply temperature, return temperature, exergy quality, and the interaction between the storage tank and the surrounding energy system.

A common reduced-order approach is the **one-dimensional multi-node model**. The tank is divided vertically into a finite number of well-mixed layers. Each node represents a control volume with a uniform temperature, while the collection of nodes resolves the axial temperature profile along the tank height.

The multi-node approach is widely used because it offers a useful compromise between:

- single-node fully mixed models, which cannot represent stratification;
- detailed multidimensional CFD, which can resolve local flow and buoyancy phenomena but at much higher computational cost.

Classic and later studies have shown that multi-node models can reproduce stratified tank behaviour effectively for many system-level applications, while model accuracy remains sensitive to node count, time step, inlet-flow representation, and operating conditions [1–4].

This repository contains:

- <code>storage1d.py</code>: the current reduced-order multi-node implementation;
- <code>ExampleScript.py</code>: four example operating scenarios and plots;
- <code>MultiNodeModel.py</code>: the original 2020 reference implementation retained for traceability.

For new work, use <code>storage1d.py</code> together with <code>ExampleScript.py</code>.

## Repository scope

The current model represents:

- vertical temperature stratification;
- equal-volume tank nodes;
- charging;
- discharging;
- idle periods;
- uniform ambient heat loss;
- optional axial thermal conduction;
- time-varying signed mass flow;
- time-varying charging inlet temperature;
- time-varying ambient temperature;
- arbitrary initial vertical temperature profiles.

The model is deliberately lightweight and transparent. It is suitable for research prototypes, teaching, sensitivity studies, and integration into larger energy-system workflows where full CFD detail is unnecessary.

## Scientific basis of the multi-node approach

### Vertical discretisation

A tank of height H and volume V is divided into N equal vertical nodes.

The node height is:

$$\Delta z=\frac{H}{N}$$

The tank cross-sectional area is:

$$A=\frac{V}{H}$$

The volume and fluid mass of each node are:

$$V_i=\frac{V}{N}$$

$$m_i=\rho V_i$$

where:

- **H** = total tank height [m]
- **V** = total fluid volume [m³]
- **N** = number of nodes
- **ρ** = fluid density [kg/m³]

Each node is assumed to have a spatially uniform temperature Tᵢ.

This is the defining approximation of a multi-node model: vertical temperature gradients are represented through differences between nodes, while radial and circumferential temperature gradients are neglected.

## Node energy balance

A general node energy balance can be written conceptually as:

$$m_i c_p\frac{dT_i}{dt}=\dot{Q}_{flow,i}+\dot{Q}_{cond,i}-\dot{Q}_{loss,i}$$

where:

- **cₚ** = specific heat capacity [J/(kg·K)]
- **Q̇flow,i** = energy transport associated with fluid motion
- **Q̇cond,i** = axial conductive exchange with neighbouring nodes
- **Q̇loss,i** = heat loss to the ambient

The present implementation evaluates these contributions sequentially over each time step.

## Ambient heat loss

The user specifies a total tank heat-loss coefficient:

<code>ua_loss</code> [W/K]

The current implementation distributes this value uniformly over all nodes:

$$UA_i=\frac{UA_{loss}}{N}$$

The heat-loss rate of node i is therefore represented as:

$$\dot{Q}_{loss,i}=UA_i\left(T_i-T_{amb}\right)$$

The corresponding explicit temperature update is:

$$\Delta T_{loss,i}=\frac{UA_i\left(T_i-T_{amb}\right)\Delta t}{m_i c_p}$$

This is a simplified lumped-loss formulation. It does not distinguish between sidewall, top, and bottom heat-transfer coefficients.

## Axial conduction

Optional axial conduction between neighbouring nodes is controlled by:

<code>k_cond</code> [W/(m·K)]

The conductance between adjacent nodes is calculated as:

$$G_{cond}=\frac{k_{cond}A}{\Delta z}$$

For an interior node, the explicit conductive update follows:

$$\Delta T_{cond,i}=\frac{G_{cond}\Delta t}{m_i c_p}\left(T_{i-1}-2T_i+T_{i+1}\right)$$

End nodes exchange heat conductively with only one neighbouring storage node.

In this reduced-order model, <code>k_cond</code> should be interpreted as the coefficient used to represent axial conductive mixing in the model. It should not automatically be assumed to reproduce all physical destratification mechanisms observed in a real tank.

## Charging and discharging convention

The model uses a signed mass-flow input:

| Mass flow | Operating mode |
|---|---|
| <code>m_flow > 0</code> | Charging |
| <code>m_flow < 0</code> | Discharging |
| <code>m_flow = 0</code> | Idle |

The bottom node is index 0 and the top node is index N − 1.

Default ports are:

- charging inlet: bottom node;
- discharge outlet: top node.

Both port indices can be changed through <code>TankConfig</code>.

## Charging representation

During charging, the incoming fluid first mixes with the specified charging-inlet node.

The implementation defines:

$$\alpha=\frac{\dot{m}\Delta t}{m_i+\dot{m}\Delta t}$$

and updates the inlet node according to:

$$T_{inlet}^{new}=(1-\alpha)T_{inlet}+\alpha T_{charge}$$

Directional transport toward the opposite side of the tank is then represented using:

$$F=\min\left(1,\frac{\dot{m}\Delta t}{m_i}\right)$$

which progressively mixes neighbouring nodes in the charging direction.

This is a computationally inexpensive **directional mixing/advection approximation**. It should not be interpreted as a complete conservative discretisation of the Navier-Stokes or advection-diffusion equations.

## Discharging representation

For negative mass flow, the model transports the temperature field toward the configured discharge outlet using the same node-replacement fraction:

$$F=\min\left(1,\frac{|\dot{m}|\Delta t}{m_i}\right)$$

For the default top outlet, temperatures are propagated upward from the nodes below.

### Important modelling boundary

The current <code>storage1d.py</code> interface specifies a charging inlet temperature but does **not** independently specify a replacement-fluid temperature during discharge.

Therefore, the discharge routine should be understood as a simplified directional depletion/temperature-shift representation rather than a complete two-port constant-volume mass-and-energy balance.

For applications where cold return water, return-line temperature, multiple ports, buoyancy-driven inlet placement, or strict mass/energy conservation are important, a more complete storage model should be used.

## Numerical integration

The current implementation uses explicit time marching for:

- ambient heat loss;
- axial conduction;
- charging/discharging transport.

The model therefore requires a time step that is sufficiently small relative to the node thermal mass and transport rates.

Useful diagnostic quantities include the conductive update factor:

$$r_{cond}=\frac{G_{cond}\Delta t}{m_i c_p}$$

and the loss factor:

$$r_{loss}=\frac{UA_i\Delta t}{m_i c_p}$$

For the classical explicit 1D diffusion equation, a conductive factor not exceeding approximately 0.5 is a common stability criterion. The present code does not automatically enforce such a criterion, so time-step sensitivity should be checked when conduction is enabled.

The flow-transport fraction is explicitly limited to:

$$F\leq1$$

but the number of nodes and reporting time step can still influence numerical diffusion and the apparent thermocline thickness.

Published nodal-model studies likewise show that node count and time step can significantly affect model accuracy [3,4].

## Configuration

The current model is configured through the <code>TankConfig</code> dataclass.

~~~python
from storage1d import TankConfig

cfg = TankConfig(
    n_nodes=20,
    height=2.0,
    volume=1.0,
    rho=997.0,
    cp=4180.0,
    ua_loss=5.0,
    k_cond=0.10,
    dt=60.0,
    n_steps=120,
    charge_inlet=0,
    discharge_outlet=-1,
)
~~~

### Configuration parameters

| Parameter | Meaning | Unit |
|---|---|---|
| <code>n_nodes</code> | Number of vertical nodes | - |
| <code>height</code> | Tank height | m |
| <code>volume</code> | Fluid volume | m³ |
| <code>rho</code> | Fluid density | kg/m³ |
| <code>cp</code> | Specific heat capacity | J/(kg·K) |
| <code>ua_loss</code> | Total tank heat-loss coefficient | W/K |
| <code>k_cond</code> | Axial conduction coefficient used by the model | W/(m·K) |
| <code>dt</code> | Time step | s |
| <code>n_steps</code> | Number of simulation steps | - |
| <code>charge_inlet</code> | Charging inlet node index | - |
| <code>discharge_outlet</code> | Discharge outlet node index | - |

## Model inputs

The simulation function is:

~~~python
simulate_stratified_tank(
    cfg,
    Tin_charge,
    m_flow,
    T_amb,
    T_init,
)
~~~

Inputs are:

| Input | Meaning | Shape |
|---|---|---|
| <code>cfg</code> | Tank configuration | <code>TankConfig</code> |
| <code>Tin_charge</code> | Charging inlet temperature time series | n_steps |
| <code>m_flow</code> | Signed mass-flow time series | n_steps |
| <code>T_amb</code> | Ambient temperature time series | n_steps |
| <code>T_init</code> | Initial bottom-to-top temperature profile | n_nodes |

Temperatures are supplied in kelvin in the current examples and implementation convention.

## Model outputs

The function returns a dictionary containing:

| Output | Meaning |
|---|---|
| <code>T</code> | Full temperature history, shape (n_steps + 1, n_nodes) |
| <code>T_top</code> | Top-node temperature history |
| <code>T_bot</code> | Bottom-node temperature history |
| <code>Q_loss</code> | Instantaneous total ambient heat-loss rate |
| <code>exec_time_s</code> | Simulation execution time |

## Basic example

~~~python
import numpy as np
from storage1d import TankConfig, simulate_stratified_tank

cfg = TankConfig(
    n_nodes=20,
    height=2.0,
    volume=1.0,
    ua_loss=5.0,
    k_cond=0.10,
    dt=60.0,
    n_steps=120,
)

Tin_charge = np.full(cfg.n_steps, 60.0 + 273.15)
T_amb = np.full(cfg.n_steps, 20.0 + 273.15)
T_init = np.full(cfg.n_nodes, 20.0 + 273.15)
m_flow = np.full(cfg.n_steps, 0.10)

result = simulate_stratified_tank(
    cfg,
    Tin_charge,
    m_flow,
    T_amb,
    T_init,
)

print("Final top temperature [°C]:", result["T_top"][-1] - 273.15)
print("Final bottom temperature [°C]:", result["T_bot"][-1] - 273.15)
~~~

## Example scenarios

<code>ExampleScript.py</code> contains four scenarios.

### 1. Full charging

- initially uniform cool tank;
- hot-water charging;
- positive mass flow;
- bottom charging inlet.

### 2. Discharging

- initially charged or stratified tank;
- negative mass flow;
- top discharge outlet.

As noted above, the present reduced-order discharge formulation does not include an independently specified cold replacement-fluid temperature.

### 3. Idle storage

- zero mass flow;
- stratified initial profile;
- ambient losses;
- optional axial conduction.

### 4. Charge → idle → discharge

A combined time-varying operating schedule demonstrating use of the signed mass-flow interface.

The example script plots:

- top and bottom temperatures;
- time-height temperature fields;
- mass-flow schedules;
- selected vertical temperature profiles.

## Installation

Clone the repository:

~~~bash
git clone https://github.com/DrTol/1D_Storage_Multi-Node_Model-Python.git
cd 1D_Storage_Multi-Node_Model-Python
~~~

Install the dependencies:

~~~bash
python -m pip install numpy matplotlib
~~~

The modern <code>storage1d.py</code> model requires NumPy. Matplotlib is required for the example plots.

The legacy <code>MultiNodeModel.py</code> additionally uses SciPy.

Run:

~~~bash
python ExampleScript.py
~~~

## Legacy model

<code>MultiNodeModel.py</code> is retained as the original 2020 implementation.

It uses:

- global variables;
- SciPy <code>odeint</code>;
- separate charging and discharging flow definitions;
- ghost nodes;
- fixed input definitions inside the script.

It is retained for historical traceability and comparison. For new work, use <code>storage1d.py</code>.

## Where the model can be useful

Potential applications include:

- district heating thermal storage studies;
- hot-water buffer tanks;
- sensible heat storage;
- renewable heat integration;
- solar thermal systems;
- heat-pump systems;
- CHP and waste-heat storage;
- storage dispatch studies;
- control-concept development;
- preliminary model-predictive-control studies;
- teaching thermal stratification and reduced-order modelling;
- sensitivity studies for node count, heat loss, conduction, and flow rate.

## Where additional modelling detail is required

A 1D multi-node model cannot reproduce all physical processes occurring in real stratified tanks.

The present implementation does not explicitly resolve:

- three-dimensional buoyancy-driven flow;
- inlet jet momentum;
- plume entrainment;
- inlet diffuser geometry;
- natural-convection circulation;
- flow bypass or short-circuiting;
- variable fluid properties;
- wall thermal capacitance;
- detailed top/bottom losses;
- internal heat exchangers;
- immersed coils;
- multiple simultaneous inlet/outlet ports;
- temperature-dependent inlet-node selection;
- strict two-port mass-and-energy conservation during all operating modes.

Experimental and numerical studies have shown that simplified nodal models can become less accurate for small storage volumes, high flow rates, strong inlet temperature differences, or operating conditions in which bypass and entrainment are important [3,4].

For detailed tank design or geometry-specific analysis, experimental calibration or higher-fidelity CFD/validated nodal models may be required.

## Relationship to the broader stratified-tank repository

A broader set of 1D stratified-storage solvers is available in:

**DrTol/dh-stratified-tank**

That repository contains multiple interchangeable formulations, including:

- plug-flow;
- multi-node;
- finite-difference;
- finite-volume.

Use this repository when the focus is specifically the historical and lightweight multi-node implementation. Use <code>dh-stratified-tank</code> when comparison between different 1D numerical formulations is required.

## Validation and reproducibility

Before applying the model to engineering decisions, users should perform sensitivity checks for:

- number of nodes;
- time step;
- axial conduction coefficient;
- heat-loss coefficient;
- initial stratification;
- charging/discharging flow rate;
- inlet temperature;
- port locations.

For reproducible research, report at minimum:

- repository commit;
- number of nodes;
- tank height and volume;
- fluid properties;
- heat-loss coefficient;
- axial conduction coefficient;
- time step;
- flow schedule;
- temperature boundary conditions;
- initial temperature profile.

The current repository should be regarded as a transparent reduced-order research model, not as a universally validated storage-tank digital twin.

## Scientific background and references

The model is informed by the established literature on one-dimensional stratified storage-tank modelling.

**[1] Kleinbach, E. M., Beckman, W. A., & Klein, S. A. (1993).** Performance study of one-dimensional models for stratified thermal storage tanks. *Solar Energy, 50*(2), 155–166.  
DOI: https://doi.org/10.1016/0038-092X(93)90087-5

**[2] Unrau, C. (2017).** *Numerical Investigation of One-Dimensional Storage Tank Models and the Development of Analytical Modelling Techniques.* M.A.Sc. thesis, McMaster University, Canada.  
Repository: https://macsphere.mcmaster.ca/handle/11375/21274

**[3] Cadau, N., De Lorenzi, A., Gambarotta, A., Morini, M., & Rossi, M. (2019).** Development and Analysis of a Multi-Node Dynamic Model for the Simulation of Stratified Thermal Energy Storage. *Energies, 12*(22), 4275.  
DOI: https://doi.org/10.3390/en12224275

**[4] Saloux, E., & Candanedo, J. A. (2019).** Modelling stratified thermal energy storage tanks using an advanced flowrate distribution of the received flow. *Applied Energy, 241*, 34–45.  
DOI: https://doi.org/10.1016/j.apenergy.2019.02.075

These references describe the broader scientific context of multi-node storage modelling. They should not be interpreted as validation of every simplification used in this particular Python implementation.

## Citation

If this repository contributes to scientific work, please cite the repository and the most relevant methodological references above.

Suggested software citation:

**Tol, H. İ.** *1D Multi-Node Model for Stratified Thermal Energy Storage in Python.* GitHub repository: <code>DrTol/1D_Storage_Multi-Node_Model-Python</code>.

The previous README incorrectly referred to <code>pressure_loss_calculator-Python</code> in the citation section; that reference has been corrected here.

## License

This repository is currently distributed under **CC0 1.0 Universal**, as specified in the repository <code>LICENSE</code> file.

CC0 permits very broad reuse and does not legally require attribution. Nevertheless, **scientific citation is strongly encouraged** when the model contributes to research, publications, reports, teaching material, or derivative engineering tools.

## Acknowledgements

Above all, I give thanks to **Allah, The Creator (C.C.)**, and honor His name **Al-‘Alīm (The All-Knowing)**.

This repository is lovingly dedicated to my parents who have passed away, in remembrance of their guidance and support.

I also thank **ChatGPT by OpenAI** for support in reviewing and improving the Python implementation and technical documentation.

---

**Keywords:** stratified thermal energy storage Python, multi-node storage tank model, stratified hot water tank, thermal storage modelling, district heating thermal storage, sensible heat storage, hot water storage Python, thermal stratification model, multi-node tank simulation, 1D thermal storage model, TES Python, district heating Python, heat pump thermal storage, solar thermal storage, buffer tank modelling, reduced-order thermal model, stratified tank simulation, axial conduction storage tank.
