<text about G+Smo and its organization>

# Guidelines (Contributor Guidance)

The proposed projects in our [Ideas List](https://github.com/gismo/gismo/wiki/_new#ideas-list).

For every idea we list the mentors involved, the academic topic it relates to, the skills we require from you and the skills you'll obtain

## What do we want to know from you?

1. Provide a brief motivation why you are interested in G+Smo
2. Provide details on your earlier experience with Computer-Aided Design and Computer-Aided Analysis (e.g., FEM, CFD)
3. Tell us which project you are interested in (see the [Ideas List](https://github.com/gismo/gismo/wiki/_new#ideas-list)).
4. Tell us how your skills relate to the skills required by the proposed project.

# Ideas List

Before you apply, please check our application guidelines

## Project 1: GPU acceleration of G+Smo

*Push core functionalities of G+Smo to the GPU! Spline evaluation, fitting routines, parametrization or assembly of Partial Differential Equations (PDEs); we would like to see where we can GPU-accelerate our library.*

In this project, you will develop GPU routines for the G+Smo library using [Kokkos](url)

**Mentors**: George, Maarten, Hugo

**Topics**: GPU acceleration, isogeometric analysis, fast assembly

**Difficulty**:

**Required skills**: Fluency with C++, Parallel computing (CPU), Parallel computing (GPU, optional), Kokkos (optional)

**Obtained skills**: Kokkos, Matrix assembly for PDEs, Performance analysis

**Related material**: We have started the [gsKokkos](https://github.com/gismo/gsKokkos) module where we interface with Kokkos. You'll be actively contributing to this module!

## Project 2: Distributed computing with G+Smo
*We'd like to see how big G+Smo can grow. Can we distribute computations on 10 nodes, 100 nodes, 1000...? What are the limits, and why?*

XXXX

**Mentors**: Hugo

**Topics**: Distributed computing computing, isogeometric analysis

**Difficulty**:

**Required skills**: Fluency with C++, Parallel computing (CPU), PETSc (optional), Finite Element Assembly (optional)

**Obtained skills**: MPI, OpenMP, PETSc

**Related material**: 

* [This PR](https://github.com/gismo/gismo/pull/851) in the main G+Smo library added the `decompose` method to the domain representation, allowing to distribute subdomains over different compute nodes.
* The [`gsPetsc` module](https://github.com/gismo/gsPetsc) which interfaces PETSc to G+Smo.

## Project 3: Interface modularity
*The G+Smo project has interfaces from C++ to Python, Julia and Matlab. However, interfacing its modules is still an open problem. Could you help us managing these dependencies?*

XXXX

**Mentors**: Hugo

**Topics**: Distributed computing computing, isogeometric analysis

**Difficulty**:

**Required skills**: Fluency with C++, Parallel computing (CPU), PETSc (optional), Finite Element Assembly (optional)

**Obtained skills**: MPI, OpenMP, PETSc


## Project 4: G+Smo for education
*G+Smo is widely used by academics, but not so much in teaching. We would like to build a series of interactive web-based tools (applets, notebooks, etc) in various programming languages which can be used in engineering education.*


