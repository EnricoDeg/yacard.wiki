Yacard (yat another compressible aerodynamics research code) is a high fidelity CFD code which solves the compressible Navier-Stokes equations on a multi-block structured grid.

The code is highly modularized and the components can be grouped into infrastructure and physical components.

Infrastructure components:
 - Grid generator
 - Grid manager
 - IO server
 - Timer

Physical components:
 - Numerics solver (compact finite difference scheme, compact finite difference solver, halo exchange)
 - Physics (Navier-Stokes equations)
 - GCBC (General Characteristic Boundary Conditions)
 - Sponge