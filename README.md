<p align="center">
  <img src="docs/banner.png" alt="Yezi's Playground" width="100%">
</p>

# Jireh Quantum Structures Lab

**Yezi's Playground** — reading the forces in a structure, and designing the shape you want.

Yezi's Playground is a MATLAB research platform for the analysis, shape control and optimisation of pin-jointed and cable structures. It analyses bar forces and deformations with the force method, and uses the results for shape control and design optimisation.

## Structural analysis and shape control

The force method is used to compute the bar forces in a structure, and to study how the shape changes when those forces are adjusted. Results from MATLAB are verified against OpenSees models.

## Design optimisation and quantum surrogates

Design alternatives are explored with metaheuristics and quadratic unconstrained binary optimisation (QUBO). We are also investigating whether quantum surrogate models that approximate the structural response can be used in design optimisation.

## Development and availability

The platform is being developed by Dr Hyeonju Ha at the Seismic Structures Laboratory, Department of Architectural Engineering, KOREATECH, and Jireh Quantum Structures Lab. The research code was written by Dr Ha personally, without AI. Claude, an AI coding tool, is now being used only to bring that existing code together into a single platform and to tidy it, so that researchers can go from analysis to shape control and optimisation in one place.

This repository contains only an introduction to the platform and how to use it. The core computational code is not public. It contains research that has not yet been published in journals, and it is still being revised and verified. We think that unverified code spreading early could lead to incorrect results being cited, and we also want to protect the originality of the research.

If you need the code for collaboration or validation, please contact the lab. After confirming the purpose and scope of use, we will invite you to the private repository or provide it as an executable. We plan to widen access as the related papers are published.

## About the name

"Jireh" comes from "The Lord Will Provide" (Jehovah-jireh) in Genesis 22:14. The name is a confession that every step of this research, from its beginning until now, has been grace that the Lord prepared in advance, and it carries our gratitude.

This platform keeps growing through hard work together with my coworkers. Have fun with structural research ^^

## Screenshots

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/screenshots/01_results_shape_control.png" alt="Shape control results"><br>Shape control results</td>
    <td align="center" width="33%"><img src="docs/screenshots/02_results_contour.png" alt="Bar-force colour contour"><br>Bar-force colour contour</td>
    <td align="center" width="33%"><img src="docs/screenshots/03_optimisation.png" alt="Design optimisation convergence"><br>Design optimisation convergence</td>
  </tr>
</table>
