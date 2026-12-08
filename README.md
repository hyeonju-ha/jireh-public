<p align="center"><img src="docs/banner.png" alt="Yezi's Playground home screen" width="80%"></p>

# Jireh Quantum Structures Lab

**Yezi's Playground**: reading the forces in a structure, and designing the shape you want.

I simply wanted a tool that makes research easier: pick a structure, run it, and get the results, checks and paper-ready figures in one place.

It is a MATLAB research platform for the analysis, shape control and optimization of pin-jointed and cable structures. The force method gives the bar forces and deformations, and those results feed shape control and design optimization.

## Key features

**What's included**
- 23 examples in a 2D / 3D / Benchmark gallery, from 3-bar and 10-bar trusses to cable nets, a Geiger dome, a 60-bar ring and a timber geodesic dome. Each example has a load case dropdown, and 3D models can be rotated by dragging.
- Model editor: enter nodes, bars and EA, loads, supports and the problem definition, and the model is saved as an input file in the same format as the examples.
- Literature comparison: examples are linked to the papers they come from (Saeed 2014; Shon, Kwan and Lee 2014; You 1997; Kwan and Pellegrino 1993; Turco 1998; Ha 2018), and the Literature tab compares the results side by side.
- 19 optimization methods: SA, TS, VNS, BCGA, RCGA, (μ+λ) ES, (μ,λ) ES, DE, PSO, BPSO, ACO, EDA, SQP, PS, DP, B&B, GA-TS I, GA-TS II and DE-TS, each with its problem definition, flowchart and pseudocode.
- Mac launcher: double-click to open the platform without the MATLAB desktop.

**What you can do**
- Structural analysis: the force method step by step, with the equilibrium matrix, its rank, self-stress states and mechanism modes, then displacements, bar forces, stresses and strains, reactions and elongations.
- Shape control: actuator elongations (e₀) that meet target nodal displacements. Actuators can be placed by clicking bars, and the result is recalculated at once.
- Design optimization: section (weight) optimization under stress, buckling and displacement limits, with playback of the convergence and of the bar sections changing at each iteration.
- Verification: equilibrium and compatibility residuals, and automatic comparison with OpenSees, including shape control checked with initial strains in the finite element model.
- Display: colour contours (Smooth, Red, Blue), deformed shapes with automatic or set scale, playback and GIF export, show and style options, and SI, mm–MPa or US units.
- Result management: each run gets its own result folder and HTML report. Earlier results can be reopened, and only the missing steps are computed.
- Quantum surrogates: load decomposition with index-based quantum circuits, circuit previews and QUBO templates.
- Paper-ready figures: graphs for papers and posters, exported as figures or CSV/MAT data.

<table align="center">
  <tr>
    <td align="center"><img src="docs/screenshots/00_example_gallery.png" alt="Example gallery" width="270"></td>
    <td align="center"><img src="docs/screenshots/05_report.png" alt="HTML run report" width="270"></td>
    <td align="center"><img src="docs/screenshots/06_paper_figures.png" alt="Paper-ready figures" width="270"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Example gallery</b></sub></td>
    <td align="center"><sub><b>HTML run report</b></sub></td>
    <td align="center"><sub><b>Paper-ready figures</b></sub></td>
  </tr>
</table>

## Structural analysis and shape control

The force method gives the bar forces in a structure, and the platform shows how the shape changes when those bar forces are adjusted. MATLAB results are verified against OpenSees models.

<table align="center">
  <tr>
    <td align="center"><img src="docs/screenshots/01_bar_forces.png" alt="Bar-force colour contour" width="270"></td>
    <td align="center"><img src="docs/screenshots/02_shape_control.png" alt="Actuator shape control" width="270"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Bar-force colour contour</b></sub></td>
    <td align="center"><sub><b>Actuator shape control</b></sub></td>
  </tr>
</table>

## Design optimization and quantum surrogates

Design alternatives are explored with metaheuristics and quadratic unconstrained binary optimization (QUBO). The research also asks whether quantum surrogates that approximate structural responses can be used in design optimization.

<table align="center">
  <tr>
    <td align="center"><img src="docs/screenshots/03_weight_history.png" alt="Weight history" width="270"></td>
    <td align="center"><img src="docs/screenshots/04_convergence.png" alt="Convergence" width="270"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Weight history</b></sub></td>
    <td align="center"><sub><b>Convergence</b></sub></td>
  </tr>
</table>

## Development and availability

I simply wanted to build a tool that is good to use in research, and Yezi's Playground is that tool. It was devised by Dr. Hyeonju Ha (Seismic Structures Laboratory, Department of Architectural Engineering, KOREATECH, and Jireh Quantum Structures Lab). The research code inside it was written long ago together with coworker Dr. Shon, so the core code is difficult to make public. Claude, an AI coding tool, was used to bring that code together into a single platform.

If you need the code for joint research or verification, please contact the lab.

## About the name

"Jireh" comes from "Jehovah Jireh" in Genesis 22:14, "The Lord will provide." It is a confession that every step of this research, from the very beginning until now, has been grace the Lord prepared in advance, and it carries our gratitude.

This platform keeps growing through hard work together with my coworkers. Have fun with structural research 🙂
