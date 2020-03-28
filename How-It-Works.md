 # Contents
1. [Overview](#overview)
2. [Modeling Framework](#modeling-framework)
3. [Finite Element Geometry & Mesh Generation](#finite-element-geometry-and-mesh-generation)
4. [RVE Network Generation](#rve-network-generation)

# Overview
The code provided here was modified from the Barocas Lab multiscale finite element code, which has been used to model various fibrous tissues. Briefly, representative volume elements (RVEs) at the Gauss integration points of the finite element model are used to model fiber network mechanics in place of a constitutive model. For a more thorough background on this multiscale finite element modeling framework, please consult the following papers:
*   Chandran, P. L., and Barocas, V. H. (August 14, 2006). "Deterministic Material-Based Averaging Theory Model of Collagen Gel Micromechanics." ASME. J Biomech Eng. April 2007; 129(2): 137–147. [https://doi.org/10.1115/1.2472369](https://doi.org/10.1115/1.2472369)
*  Chandran, P.L., Stylianopoulos, T., & Barocas, V.H. (2008). Microstructure-Based, Multiscale Modeling for the Mechanical Behavior of Hydrated Fiber Networks. Multiscale Modeling & Simulation, 7, 22-43. [https://doi.org/10.1137/070689504](https://doi.org/10.1137/070689504)

# Modeling Framework 
The modeling framework used is shown below (graphic adapted from Amy Claeson): 
![](https://user-images.githubusercontent.com/26487423/77588614-388ca280-6eb8-11ea-849c-b7e06338a174.PNG)

# Finite Element Geometry & Mesh Generation
Model geometry was 
![](https://user-images.githubusercontent.com/26487423/77831333-81349d80-70fc-11ea-99fb-78f1700773e9.PNG)

![](https://user-images.githubusercontent.com/26487423/77831334-842f8e00-70fc-11ea-9672-2a38c204ce8e.PNG)
# RVE Network Generation
