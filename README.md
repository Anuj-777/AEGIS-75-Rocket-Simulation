🚀 AEGIS-75 | High-Power Rocket Flight Simulation

A six-degree-of-freedom (6-DOF) flight simulation of a
75 mm high-power sounding rocket developed using Python
and RocketPy.

The project integrates solid rocket propulsion, aerodynamic
modelling, atmospheric forecasting, flight dynamics,
stability analysis, and dual-deployment recovery.

## Project Overview

AEGIS-75 investigates the flight performance of a
high-power sounding rocket through numerical simulation.

The model incorporates:
- Six-degree-of-freedom flight dynamics
- AeroTech M1850W solid rocket motor
- Power-on and power-off aerodynamic drag models
- GFS forecast atmospheric conditions
- Aerodynamic stability analysis
- Dual-deployment parachute recovery

## Technical Stack

- Python 3.14
- RocketPy 1.14.0
- NumPy
- SciPy
- Pandas
- Matplotlib
- Jupyter Notebook

## Rocket Specifications

| Parameter | Value |
|---|---:|
| Diameter | 75 mm |
| Length | 3.10 m |
| Empty Mass (without motor) | 18.0 kg |
| Loaded Mass | 22.87 kg |
| Nose Cone | Von Kármán |
| Fin Configuration | Four Trapezoidal Fins |
| Motor | AeroTech M1850W |
| Recovery | Dual Deployment |
| Rail Length | 6 m |
| Launch Inclination | 85° |

## Motor Specifications

| Parameter | Value |
|---|---:|
| Propellant Mass | 2.956 kg |
| Motor Dry Mass | 1.91 kg |
| Burn Time | 4.01 s |
| Average Thrust | 1679.50 N |
| Maximum Thrust | 2411 N |
| Total Impulse | 6734.78 Ns |

## Launch Environment

Atmospheric conditions obtained using RocketPy's
GFS Forecast Atmospheric Model.

| Parameter | Value |
|---|---:|
| Latitude | 19.15025° |
| Longitude | 73.23245° |
| Elevation | 72.56 m |
| Launch Date | 30 December 2026 |
| Surface Pressure | 100000 Pa |
| Surface Temperature | 305.37 K |
| Air Density | 1.1408 kg/m³ |
| Surface Wind Speed | 4.66 m/s |

## Simulation Results

| Parameter | Result |
|---|---:|
| Apogee | 3936.64 m |
| Time to Apogee | 29.41 s |
| Total Flight Time | 271.70 s |
| Rail Exit Velocity | 27.58 m/s |
| Maximum Velocity | 271.93 m/s |
| Maximum Mach | 0.784 |
| Maximum Dynamic Pressure | 40.40 kPa |
| Maximum Powered Acceleration | 95.92 m/s² |
| Maximum Stability Margin | 12.97 calibers |
| Impact Velocity | -6.34 m/s |

These are numerical simulation outputs, not
experimentally validated flight measurements.

## Simulation Visualizations

### Rocket Geometry
![Rocket Geometry](images/rocket_geometry.png)

### 3D Flight Trajectory
![Flight Trajectory](images/trajectory3d.png)

### Elevation Profile
![Elevation Profile](images/elevation_profile.png)

### Linear Kinematics
![Linear Kinematics](images/kinematics.png)

### Aerodynamic Stability
![Stability](images/stability.png)

### Aerodynamic Forces
![Aerodynamic Forces](images/aerodynamic_forces.png)

### Energy Analysis
![Energy Analysis](images/energy.png)

## Repository Structure

- `AEGIS75_RocketPy.ipynb` - Main simulation notebook
- `AeroTech_M1850W.rse` - Motor thrust specification
- `NACA0012-radians.txt` - Airfoil data
- `powerOnDragCurve.csv` - Power-on drag coefficients
- `powerOffDragCurve.csv` - Power-off drag coefficients
- `Aegis75_FlightData.csv` - Exported flight solution
- `Aegis75_Trajectory.kml` - Google Earth trajectory
- `Project Aegis 75.pdf` - Project report
- `images/` - Simulation visualizations

## Installation

Clone the repository:

    git clone https://github.com/Anuj-777/AEGIS-75-Rocket-Simulation.git

Navigate into the repository:

    cd AEGIS-75-Rocket-Simulation

Create a virtual environment:

    python -m venv .venv

Activate the environment (Windows):

    .venv\Scripts\activate

Install dependencies:

    pip install -r requirements.txt

## Running the Simulation

Open `AEGIS75_RocketPy.ipynb` using VS Code
or Jupyter Notebook.

Select the project virtual environment and execute
the notebook cells sequentially.

## Limitations

- Results depend on the selected atmospheric forecast.
- Aerodynamic coefficients are model inputs and
  introduce modelling uncertainty.
- Simulation outputs have not been validated against
  experimental flight data.
- Manufacturing tolerances and structural deformation
  are not fully represented.

## Author

Anuj Mangaj

B.Tech. (Hons.) Aerospace Engineering
Indian Institute of Technology Kharagpur

GitHub: https://github.com/Anuj-777

## Acknowledgements

- RocketPy Development Team
- AeroTech Rocket Motors
- Open-source Aerospace Community

