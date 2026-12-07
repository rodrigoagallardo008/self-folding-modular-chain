# Self-Folding Modular Chain Robot

Can a single chain fill a target shape? The team searched for a continuous path through a model, converted each turn into a joint angle, and tested the sequence with a 12-module prototype. The target forms included a stool, a side table, and a set of steps.

![Studio sequence showing the team’s modular folding chain.](images/chain-studio-sequence.webp)

The portfolio pairs the simulated fold sequences with recordings of the physical chain. The publication documents the geometric method and the hardware. [SCF 2025 paper](https://erikdemaine.org/papers/ChainRobot_SCF2025/)

**Project team** · Sergio Mutis, Alexander Htet Kyaw, Rodrigo Gallardo, and Diana Mykhaylychenko. Erik Demaine is a publication coauthor.

[Illustrated project on Rodrigo Gallardo’s portfolio](https://www.rodrigogallardo.com/selffoldingmodularchain)

## Prototype geometry

| File | Use |
| --- | --- |
| [Ring model (STEP)](fabrication/ring/ring.step) | Import the solid into CAD or a STEP-capable slicer. Check the fit against the mating module before making a set. |
| [First iteration (PDF)](fabrication/iteration-01.pdf) | Compare the early module drawing with the ring model. |

The [team’s project page](https://www.sergiomutis.com/mit-universal-folding-chain-robot) shows the folding simulations and prototype. The archived ring files document one part of the 12-module assembly.

## Module parts

| Part | Use in the 12-module prototype |
| --- | --- |
| Spherical shell | Houses the circular socket and slotted joint opening. |
| Articulated arm | Connects adjacent units so the chain can fold and rotate. |
| Printed ring | The [STEP solid](fabrication/ring/ring.step) preserves the archived ring geometry for CAD inspection. |

[Sergio Mutis’s assembly study](https://www.sergiomutis.com/mit-universal-folding-chain-robot) documents the module architecture and his work implementing the folding algorithm.
