# ANSYS Fluent — Advanced CFD Toolkit

> Post-processing and analysis tools for advanced ANSYS Fluent CFD simulations
> spanning three domains: **Multiphase VOF with Overset Mesh**, **External Aerodynamics**,
> and **Electronics Thermal (Icepak)**.
>
> All techniques are applied to industrial-scale projects and integrated with
> the ANSYS ROM Prep → Twin Builder → PyTwin digital twin pipeline.

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python)](https://python.org)
[![ANSYS Fluent](https://img.shields.io/badge/ANSYS-Fluent%20%7C%20Icepak-FFB500?logo=ansys)](https://ansys.com)
[![Techniques](https://img.shields.io/badge/Techniques-Overset%20Mesh%20%7C%20Dynamic%20Mesh%20%7C%20VOF%20%7C%20k%E2%80%91%CF%89%20SST-0077B6)]()

---

## Domains & Techniques

### 1. Multiphase VOF — Moving Boundary (Overset Mesh)

**Technique: Overset Mesh (Chimera Grid)**

Overset Mesh overlays a body-fitted "component mesh" on a fixed "background mesh",
allowing large-displacement motion without remeshing. Combined with VOF free-surface
tracking, it captures the complete fluid deposition physics.

```
Nozzle mesh (moving)
    + Background mesh (stationary domain)
    → Fluent interpolates fields at overlap zone each time step
    → VOF phase fraction tracks fluid/air interface
    → Parametric study: flow rate × viscosity × nozzle diameter → bead geometry
    → ROM Prep → .twin → PyTwin for real-time process optimization
```

**Physics solved:**
- Incompressible Navier-Stokes (PISO pressure-velocity coupling)
- VOF (Volume of Fluid) free-surface tracking
- Non-Newtonian viscosity (Power-Law / Carreau models)
- Surface tension (CSF — Continuum Surface Force model)

**Key outputs:**
| Parameter | Description |
|-----------|-------------|
| Bead width/height | Geometric quality of deposited material |
| Reynolds number | Flow regime (laminar required for precision) |
| Capillary number Ca | Viscous vs surface tension balance |
| Inlet backpressure | Nozzle pressure drop (Hagen-Poiseuille + Fluent) |
| Air entrapment fraction | Void defect indicator |

---

### 2. External Aerodynamics — Automotive CFD

**Technique: k-ω SST RANS, Steady-State**

CAD preparation in **SolidWorks** and **ANSYS SpaceClaim** (geometry defeaturing,
virtual wind tunnel creation) → Fluent meshing (poly-hexcore) → k-ω SST solver.

**Parametric study:** velocity × yaw angle × ride height → Cd, Cl, Cm

```
Parametric study (30+ design points)
    → ANSYS ROM Prep → digital twin of vehicle aerodynamics
    → PyTwin: predict Cd/Cl at any operating condition in <1ms
```

**Aerodynamic metrics computed:**
- Drag coefficient Cd, Lift coefficient Cl (front/rear split)
- Yaw moment coefficient Cm (crosswind stability)
- Drag component breakdown: pressure vs friction, per body zone
- Wake velocity deficit, momentum thickness
- Convergence monitoring: Cd std deviation < 0.0005 over 200 iterations

---

### 3. Electronics Thermal — ANSYS Icepak (CPU Heat Flow)

**Technique: Conjugate Heat Transfer, Thermal Resistance Network**

ANSYS Icepak simulates electronics thermal management with component-level
heat sources, fan-driven airflow, and detailed heatsink geometry.

**Parametric study:** CPU power × airflow rate → T_junction

```
Icepak parametric study
    → ANSYS ROM Prep → Tj(P, Q) digital twin
    → Real-time thermal management: predict safe operating envelope
```

**Capabilities:**
- Thermal resistance extraction (R_jc, R_cs, R_sa)
- Heatsink effectiveness: Dittus-Boelter forced convection correlation
- Component-level safety factor (T_j vs T_j_max)
- PCB-level multi-component thermal assessment

---

### 4. Dynamic Mesh — Transient Moving Boundaries

**Technique: Dynamic Mesh (Layering + Remeshing + Smoothing)**

Used for transient simulations where topology changes are needed:
- Prescribed displacement / velocity profiles
- Spring-analogy node smoothing
- Local remeshing triggered by skewness threshold
- Mass flow balance verification for quality assurance

---

## Pipeline Integration

All three domains follow the same E2E workflow:

```
ANSYS Fluent (CFD)
    │  Parametric study: 30–100 design points
    ▼
ANSYS Static ROM Prep
    │  Design points → .rom file
    ▼
ANSYS Twin Builder
    │  .rom → .twin (validated R² > 0.99)
    ▼
PyTwin / Python
    │  Millisecond-speed evaluation, ML dataset generation
    ▼
Digital Twin / ML Model
```

See [ansys-digital-twin-e2e](https://github.com/anujntu1/ansys-digital-twin-e2e)
for the complete pipeline implementation.

---

## Installation

```bash
git clone https://github.com/anujntu1/fluent-advanced-cfd-toolkit.git
cd fluent-advanced-cfd-toolkit
pip install -r requirements.txt
```

---

## Quick Start

```python
from src.overset_mesh_analysis import ParametricDispensingStudy
import numpy as np

study = ParametricDispensingStudy(traverse_speed_mm_s=10.0)
df = study.run_full_study(
    flow_rates=np.array([2, 4, 6, 8]),        # mm³/s
    viscosities=np.array([0.5, 1.0, 2.0]),    # Pa·s
    diameters=np.array([0.3, 0.5, 0.8]),      # mm
)
print(df[["flow_rate_mm3_s", "bead_width_mm", "reynolds_number", "bead_quality_score"]])
```

```python
from src.aerodynamics_analysis import AeroReferenceConditions, AerodynamicParametricStudy
import numpy as np

ref = AeroReferenceConditions(velocity_m_s=30.0, reference_area_m2=2.2)
aero = AerodynamicParametricStudy(ref)
df = aero.run_sweep(
    velocities=np.array([20, 30, 40]),
    yaw_angles=np.array([0, 5, 10, 15]),
    ride_heights=np.array([100, 130, 160]),
)
print(df[["velocity_m_s", "yaw_deg", "Cd", "Cl", "L_D_ratio"]])
```

---

## Run the Demo

```bash
python examples/advanced_cfd_demo.py
```

Generates a 6-panel dashboard covering all three domains with parametric study results.

---

## Author

**Anuj Chauhan, Ph.D.**  
Section Manager, Software R&D — Pegatron Corporation  
[LinkedIn](https://www.linkedin.com/in/anuj-chauhan-phd-5a8ba411a/) | anujntuchem@gmail.com
