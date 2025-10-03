# Density Functional Theory Consept and Calculation of Zinc Oxide Semiconductor Surface

## Description

Zinc Oxide $(ZnO)$ and several metal oxides $(MO)$ studied since last few decades till now. They act as a semiconductors with a wide band gap through to an insolators. They have optical, electrical and magnetic properties. Zinc oxide (ZnO) is an II to VI compound semiconductor with
a wide direct band gap of $\approx3.4$ eV and a comparatively large exciton binding energy of $\approx60$ meV at room temperature (300K). Its applications span from detecting ultraviolet waves to identifying various gases like ethanol or toxic gases such as Hydrogen Sulfide and Amonia. The density functional theory model $(DFT)$ had been implemented in this article using Quantum Espresso software packages $(QE)$ for doing calculation as the stable surface structure (for $ZnO$ the $(10\bar{1}0)$ surface), finding the stable position for oxygen and Zinc at the surface, fermi energy and the density of charge at the surface comparing with it at the bulk structure by doing the simulation on the bulk $ZnO$ structure and the $(10\bar{1}0)$ surface for wurtzite structure.

## code

The simulation had been done using Quantum espresso software. Starting by running the command (pw.x) with the input file ZnO.relax.in inside simulation/in/ directory. After providing the stable structure, the same command (pw.x) had been used with the input file ZnO.scf.in inside ./simulation/in/ directory for doing the self consistency field algorithm. Finally, the command (pp.x) had been used for running the post process calculation to find the charge density with the input file ZnO.pp.in inside ./simulation/in/ directory, then the charge density data had been saved in the output file ZnO.density inside the directory (./simulation/data/density/).

## Paper

The paper that summaries and have the details for all calculations results is shown in the (docs/) folder
