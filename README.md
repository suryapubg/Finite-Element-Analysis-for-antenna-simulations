This repository contains python codes that perform finite element analysis of various antenna structures. These codes used rectangular meshing and plane wave approximation 
boundary conditions to simulate antenna configurations. Nedelec basis functions are used to solve the vector helmholtz equation in order to extract field data and find out 
currents in the PEC boundaries. The currents in PEC boundaries are used to find out the radiation pattern, directivity is calculated from the obtained radiation pattern.

Impedance and s parameters are calculated by using magnetic vector and scalar potential formulation of the electric field. The obtained scalar helmholtz equation is solved 
by using standard edge basis functions along with non-reflecting boundaries. Vector helmholtz equation is not used in impedance calculation as impedance only depends on few 
neighbors to the source and the non reflective boundary approximation is good enough for impedance calculations, vector helmholtz equation needs PML boundary for accurate 
impedance calculation which is very computationally expensive.

A simplified method of moments approach using pulse basis functions is used to model an air filled horn antenna structure, RWG basis functions are not used here as they are
too computationally expensive, impedance is calculated by finding out current distribution and using the induced EMF method, Method Of Moments is used here as horn antenna
structure is very large compared to wavelength.
