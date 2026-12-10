---
layout: project
title: Desinging a Wrench
description: MAE 3270
technologies: N/A
image: 
---
For this project, a non-ratcheting, 3/8-inch drive, horizontally indicating torque wrench rated for 600 in-lbf had to be designed. The handle had to be sized to deflect at least 1 inch at the rated torque. Safety factors of 2.0 for static strength, 2.0 for fracture propagation from a 0.04 defect, and 1.5 for fatigue at 10◦ completely reversed cycles required to be met by the design. Starting with a baseline M42 steel design that failed on deflection (0.421 in) and fracture formation (SF 1.06), a MATLAB beam model was used to iterate on material and handle geometry. Quenched and tempered AISI 4340 steel with a 20-inch moment arm and a 0.38 × 0.50 handle cross-section [with a wider head at the drive] is used in the final design. With a nominal stress of 49.9 ksi and a deflection of 1.147 in, the hand calculation yielded safety factors of 4.35 (yield), 3.63 (crack growth), and 2.09 (fatigue). ANSYS was used to assess a CAD model created in Autodesk Fusion under the 600 in-lbf stress. Within 3% of the beam prediction, the FEM provided a handle stress of 48.4 ksi, a load-point deflection of 1.21 in, and a sensitivity of roughly 0.0020 in per in-lbf. Additionally, it revealed a local peak at the drive-to-handle connection of roughly 97 ksi, a stress concentration that the beam model is unable to represent. The design at that place satisfies the static requirement but falls short of the fatigue and crack-growth requirements. This illustrates why hand calculations are useful for sizing but require FEM to verify local specifics. The design costs roughly $0.96 for raw materials and weighs approximately 1.08 pounds. Since 4340 is not naturally corrosion-resistant, additional work would improve the connection geometry, validate the FEM peak with a mesh convergence analysis, and apply a corrosion-protective finish.


Please find the report attached [here]({{ "assets/MAE 3720 Last HW .pdf" | relative_url }}).

