This module solves the Brownian translation and rotation of spherical particles without hydrodynamic interactions using the Euler-Maruyama scheme.

The translational equation of motion is:

   `dX = K·X·dt + Mt·F·dt + sqrt(2·kb·T·dt)·Bt·dWt`

Where:

* X - Positions
* Mt - Translational mobility -> Mt = Dt/kT
* K - Shear matrix
* dWt- Brownian noise vector (gaussian numbers with mean=0, std=1)
* Bt - Bt*Bt^T = Mt -> i.e Cholesky decomposition B=chol(Mt) or Square root Bt=sqrt(Mt)

The rotational equation of motion is [1]:

   `dphi =  Mr·Tor·dt + sqrt(2·kb·T·dt)·Br·dWr`

   `Q[t+dt] = dQ*Q[t]`

Where:

* dphi - Rotation vector
* Tor - Total torque acting on the particles
* Mr - Rotational mobility -> Mr = Dr/kT
* Q - Quaternion encoding the orientation of the particles
* dQ - Quaternion encoding the rotation vector
* dWr- Brownian noise vector (gaussian numbers with mean=0, std=1)
* Br - Br*Br^T = Mr -> i.e Cholesky decomposition Br=chol(Mr) or Square root Br=sqrt(Mr)
* \* - Product between 2 quaternions

Particles are spherical, so the translation and the rotation are uncoupled

**Test**

The module has being tested using the analytical result for the mean value of the angle formed by the orientation of the particle at time t_0 and the orientation of the particle at time t_0+t [2]:

`<cos(theta)>(t)=exp(-2·Dr·t)`

Where Dr = kb·T/(8·pi·vis·rh^3) is the rotational diffusion coefficent.

The test has been made using the code testBDR.cu

In figure 1 we can see the comparation between the analytical solution and the results of the simulation for two cases:
* r = 3; kbT = 3; viscosity = 2/(8*pi) (green)
* r = 3; kbT = 1; viscosity = 4/(8*pi) (red)

![](https://github.com/PabloPalaciosAlonso/UAMMD-extensions/blob/master/Test.png)

In both cases the agreement between the simulation and the analytical case are execelent.

**References**

[1] https://aip.scitation.org/doi/10.1063/1.4932062

[2] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5453791/

