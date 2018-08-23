TODO List
=========

The following are the major things to be done.

Make the code dimension-independent
-----------------------------------
Much of the code is already dimension-independent. However, the following major things are left:
- Mesh structures. This will probably be the most time-taking part. Needs new indices in some mesh connectivity structures.
- Numerical fluxes. The Roe and HLLC fluxes are still not dimension-independent.
The rest should be reasonably straghtforward.

MPI
---
The code is currently only thread-parallel. We need to read in a partitioned grid and implement communications in the flux (and flux-jacobian) computation, gradient computation and solution reconstruction routines.
