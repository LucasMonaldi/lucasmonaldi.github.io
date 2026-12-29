---
excerpt: 'A numerical study on the evolution of the triple point in unsteady Mach reflections, validated against experimental and theoretical data.'
---
In this research, we focus on the **triple point**: the specific junction where three shock waves meet during an explosion. Understanding its trajectory is crucial because it defines the boundary of the most destructive pressure zones near the ground.

**What did we do?**
We simulated a sudden energy release generating a cylindrical shock wave. As this wave travels along a straight wall, the point where it meets the surface rises, forming what is known as the "Mach stem." Using **OpenFOAM<sup>TM</sup>**, we tracked this trajectory and compared it with classical pseudo-steady mathematical models and experimental data.

**Key Findings:**
* **Solver Precision:** The KNP scheme accurately captured the evolution of the unsteady process, showing high fidelity in the early stages of the reflection.
* **Physical Deviations:** We noted that as the wave progresses ($x > 3.5$ m), numerical results begin to deviate from simplified theories. This highlights why high-fidelity CFD is essential for real-world safety assessments where simple formulas might fall short.

**Why it matters:**
Predicting the triple point's height allows engineers to determine how high a structure must be to be hit by the maximum pressure zone of a blast. This paper is part of my series of validations on shock wave physics.

![Triple Point Trajectory](/images/paper_trayectoria.jpg)
*Figure: Triple Point trajectory in Schlieren images. The incident and reflected shock waves, the Mach stem, and the contact discontinuity are also observed.*
