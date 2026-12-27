# Design and Analysis of a Thrust Frame
 
Internship project at the Defence Research and Development Laboratory (DRDL), Hyderabad, May to July 2026.
 
## Problem
Design a minimum-mass thrust frame in AISI 321 annealed stainless steel to transfer 15 tonf of engine thrust with a factor of safety (FoS) of at least 2. The layout is a tripod with a circular plate and triangular frame, with no bracing through the central volume.
 
## Approach
Hand calculations for initial sizing, CAD in SolidWorks and FEA in ANSYS Mechanical, across ten iterations:
 
1. **Baseline sizing:** thicker legs
2. **Stiffness exploration:** solid sides, braces and an inner triangle
3. **Geometry refinement:** solid sections, taller frame and fillets
4. **Mass reduction:** thinner sections where stress margins allowed
 
## Results
 
| Design | Mass (kg) | Min. FoS |
|---|---|---|
| Initial | 12.10 | 0.17 |
| Best braced version | 23.77 | 0.35 |
| First to meet target (9 mm fillet) | 58.18 | 2.02 |
| **Final optimised** | **35.39** | **2.04** |
 
The final design is about 39% lighter than the first one that met the target.
 
## Takeaway
Changing the geometry (frame height and fillets) did far more than adding braces.
