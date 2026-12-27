# Lorenzo Raphael Cabaero: engineering portfolio

Personal portfolio of Lorenzo Raphael S. Cabaero, BS Mechanical Engineering (Mechatronics) student at De La Salle University–Manila.

**Live site:** https://enzocabaero.github.io/

## What's inside

- **Projects:** CFD and one-way FSI for a FishBAC morphing-wing UAV (thesis), shaft FEA in CalculiX, CAD in Onshape, FPV drone frame FEA and CNC, PLC control logic, machine learning and research work.
- **Interactive pieces:**
  - airflow around a morphing NACA 0015 from a vortex-panel solution
  - a fly-by-wire PLC simulator with a 2D control stick
  - a cryogenic propellant loading simulator
  - a PID temperature-control simulator
  - 3D models built with three.js
- **Leadership and experience:** ASHRAE, ASME, PSME and the Philippine Robotics Team, with event photos.
- **Downloads:** the resume, the 10-page PDF portfolio and eight project papers in `docs/`, and project notebooks in `notebooks/`, all linked from the site.

## Structure

| Path | Contents |
|---|---|
| `index.html` | The whole site: markup, styles and scripts in one file |
| `img/` | Project images, charts, event photos and organization logos |
| `lib/` | three.js r147 and its loaders and controls, served locally |
| `models/` | 3D models packaged as JavaScript, so the site works without a build step |
| `docs/` | Resume, PDF portfolio and project papers |
| `notebooks/` | Jupyter notebook for the solar irradiance forecasting project |
| `fonts/` | Barlow and Barlow Condensed, self-hosted (SIL Open Font License) |

## Run locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Contact

enzocabaero@gmail.com · [LinkedIn](https://www.linkedin.com/in/lorenzocabaero-636781216)
