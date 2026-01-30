The [Geometry + Simulation Modules](https://github.com/gismo/) (pronounced *gismo* or *gizmo*) is an organization developing open-source software for [**Isogeometric Analysis**](https://doi.org/10.1016/j.cma.2004.10.008) (IGA), which aims to bridge Computer-Aided Design with Finite Element Analysis. The library is written in C++ with interfaces to [C](https://github.com/gismo/gsCInterface), [Python](https://pypi.org/project/pygismo/) and [Julia](https://gismo.github.io/julia/).

The G+Smo community consists of an active group of researchers from academia (e.g., Inria Sophia-Antipolis, TU Delft, TU Eindhoven, JKU Linz, University of Pavia) and industry (e.g., MTU Aero Engines), which organizes an [annual event](../Events) and which meets frequently in online meetings.

---

# Guidelines (Contributor Guidance)

In our [Ideas List](https://github.com/gismo/gismo/wiki/_new#ideas-list) we provide some ideas for possible projects participating in the Google Summer of Code 2026. These projects are indicative and broadly defined, leaving some room for adaptation to your personal profile and curiosities.

#### Mentors 
For every idea we list the mentors involved. These mentors (indicated with a ![Static Badge](https://img.shields.io/badge/blue-0D9DE5) badge) are G+Smo contributors from any level, coming from academic or industrial partners of the library. To guarantee organization-wide knowledge transfer and coordination, every project is associated to a project administrator and main developer of G+Smo (indicated with a ![Static Badge](https://img.shields.io/badge/green-008A00) badge).

#### Topics
Every idea comes with a list of topics. These topics represent "keywords" commonly used in the academic and software engineering communities to classify a topic. 

#### Skills
For every idea we list a set of **required** and **obtained** skills. Required skills typically consist of experience with programming languages, while obtained skills will be more related to academic skills related to Isogeometric Analysis, Computer-Aided Design or Numerical Simulation. During the contribution period, we aim to teach skills and provide a fruitful "learning on the job" experience for the contributors, as is common in our academic community.

#### Related materials
For every idea we provide some links to webpages and academic articles. We do not expect you to study this in detail, but rather provide them to give you an idea or where we are on the topic, and where we would like to go.

### What do we want to know from you?

1. Provide a brief motivation why you are interested in G+Smo
2. Provide details on your earlier experience with Computer-Aided Design and Computer-Aided Analysis (e.g., FEM, CFD)
3. Tell us which project you are interested in (see the [Ideas List](https://github.com/gismo/gismo/wiki/_new#ideas-list)).
4. Tell us how your skills relate to the skills required by the proposed project.

---

# Ideas List

All proposed projects are part of ongoing academic work. Therefore, you will be able to contribute to ongoing research, supervised by members of our community who have extensive experience with student supervision across all levels. All developments will be made available open-source within the [gismo](https://github.com/gismo) organization, and possibly in open-access academic publications.

## Project 1: GPU acceleration of G+Smo

> *Push core functionalities of G+Smo to the GPU! Spline evaluation, fitting routines, parametrization or assembly of Partial Differential Equations (PDEs); we would like to see where we can GPU-accelerate our library.*

In this project, you will develop GPU routines for the G+Smo library using [Kokkos](https://kokkos.org/), for example for spline evaluation, fast formation and solution of linear systems and post-processing of spline results. Besides writing code, you will focus of the design of the [gsKokkos](https://github.com/gismo/gsKokkos) for user-friendliness, extensibility and compatibility with the main G+Smo library and its optional modules. 

**Mentors**: [![Static Badge](https://img.shields.io/badge/@gmarmarou-0D9DE5)](https://github.com/gmarmarou) [![Static Badge](https://img.shields.io/badge/@maartenhodz-0D9DE5)](https://github.com/maartenhodz) [![Static Badge](https://img.shields.io/badge/@hverhelst-008A00)](https://github.com/hverhelst)

**Topics**: GPU acceleration, isogeometric analysis, fast assembly

**Difficulty**:

**Required skills**: Fluency with C++, Parallel computing (CPU), Parallel computing (GPU, optional), Kokkos (optional)

**Obtained skills**: Kokkos, Matrix assembly for PDEs, Performance analysis

**Related material**: We have started the [gsKokkos](https://github.com/gismo/gsKokkos) module where we interface with Kokkos. You'll be actively contributing to this module!

## Project 2: Distributed computing with G+Smo
> *We'd like to see how big G+Smo can grow. Can we distribute computations on 10 nodes, 100 nodes, 1000...? What are the limits, and why?*

G+Smo's assembly has been shared-memory parallel for a long time (using OpenMP). In the last two years, we have interfaced the library with [PETSc](https://petsc.org/) for distributed linear algebra. Furthermore, we have started implementation of domain-decomposition methods for isogeometric analysis. In this project, we want to find the limits of our parallelism. Therefore, you will critically evaluate the domain-decomposition methods, the PETSc interface and run the code on High-Performance Computing (HPC) architectures (primarily CPU). Based on the bottlenecks, you will contribute to make the library more scalable.

**Mentors**: [![Static Badge](https://img.shields.io/badge/@Crazy--Rich--Meghan-0D9DE5)](https://github.com/Crazy-Rich-Meghan) [![Static Badge](https://img.shields.io/badge/@hverhelst-008A00)](https://github.com/hverhelst)

**Topics**: Distributed computing computing, isogeometric analysis

**Difficulty**:

**Required skills**: Fluency with C++, Parallel computing (CPU), PETSc (optional), Finite Element Assembly (optional)

**Obtained skills**: MPI, OpenMP, PETSc

**Related material**: 

* [This PR](https://github.com/gismo/gismo/pull/851) in the main G+Smo library added the `decompose` method to the domain representation, allowing to distribute subdomains over different compute nodes.
* The [`gsPetsc` module](https://github.com/gismo/gsPetsc) which interfaces PETSc to G+Smo.

## Project 3: Interface modularity
*The G+Smo project has interfaces from C++ to Python, Julia and Matlab. However, interfacing its modules is still an open problem. Could you help us managing these dependencies?*

The main repository of G+Smo, [gismo](https://github.com/gismo/gismo) is interfaced from C++ to [Python](https://pypi.org/project/pygismo/) and to [Julia](https://github.com/gismo/Gismo.jl) and MATLAB (experimental) via [C](https://github.com/gismo/gsCInterface). However, to exploit the modularity of G+Smo in the other languages, we want to develop a clever design which allows optional modules to be fetched independently in the other languages.

**Mentors**: [![Static Badge](https://img.shields.io/badge/@Albe21072000-0D9DE5)](https://github.com/Albe21072000) [![Static Badge](https://img.shields.io/badge/@hverhelst-008A00)](https://github.com/hverhelst) [![Static Badge](https://img.shields.io/badge/@filiatra-008A00)](https://github.com/filiatra)

**Topics**: Package management

**Difficulty**:

**Required skills**: Package management, C++, C, Python, Julia, MATLAB (optional)

**Obtained skills**: ???


## Project 4: G+Smo for engineering education
> *G+Smo is widely used by academics, but not so much in teaching. We would like to build a series of interactive web-based tools (applets, notebooks, etc) in various programming languages which can be used in engineering education.*

In this project, we build on top of our [try gismo](https://github.com/gismo/try_gismo) repository. The repository currently involves basic notebooks about splines, hosted by [Binder](https://mybinder.org/), which we like to expand towards more complicated examples involving simulation, optimization, etc. In this project, you will collaborate with developers/educators from our community to set-up several examples in Python and Julia, wrapped into notebooks. The project is a combination between theory, education and visualization. Optionally, we will expand the project towards self-hosting of notebooks for educational institutions.

**Mentors**: [![Static Badge](https://img.shields.io/badge/@jiyess-0D9DE5)](https://github.com/jiyess) [![Static Badge](https://img.shields.io/badge/@Crazy--Rich--Meghan-0D9DE5)](https://github.com/Crazy-Rich-Meghan) [![Static Badge](https://img.shields.io/badge/@Albe21072000-0D9DE5)](https://github.com/Albe21072000) [![Static Badge](https://img.shields.io/badge/@hverhelst-008A00)](https://github.com/hverhelst) 

**Topics**: Engineering education, Isogeometric Analysis, Applied Geometry

**Difficulty**:

**Required skills**: Jupyter notebooks, Python, Julia

**Obtained skills**: ???

## Project 5: Adaptive spline parameterization tools
> Since G+Smo bridges CAD and FEA, the community is leader in parametrization methods for isogeometric analysis. This includes adaptive refinement, adaptive mesh deformation and mesh re-parametrization.

**TODO: DESCRIPTIVE TEXT**


**Mentors**: [![Static Badge](https://img.shields.io/badge/@jiyess-0D9DE5)](https://github.com/jiyess) [![Static Badge](https://img.shields.io/badge/@hverhelst-008A00)](https://github.com/hverhelst) 

**Topics**: Applied geometry, spline parametrization

**Difficulty**:

**Required skills**: 

**Obtained skills**: 

## Project 6: Subdivision surfaces???


---

**Project admins**: 

* [![Static Badge](https://img.shields.io/badge/@filiatra-008A00)](https://github.com/filiatra) [Angelos Mantzaflaris](https://www-sop.inria.fr/members/Angelos.Mantzaflaris/) (Inria Sophia-Antipolis) 
* [![Static Badge](https://img.shields.io/badge/@hverhelst-008A00)](https://github.com/hverhelst) [Hugo Verhelst](https://hugoverhelst.nl) (TU Eindhoven) 

**Project mentors**: 

* [![Static Badge](https://img.shields.io/badge/@jiyess-0D9DE5)](https://github.com/jiyess)  [Ye Ji](https://jiyess.github.io/) (TU Delft) 
* [![Static Badge](https://img.shields.io/badge/@Crazy--Rich--Meghan-0D9DE5)](https://github.com/Crazy-Rich-Meghan)  Jingya Li (TU Delft)
* [![Static Badge](https://img.shields.io/badge/@gmarmarou-0D9DE5)](https://github.com/gmarmarou) Georgios Marmarou (University of Pavia) 
* [![Static Badge](https://img.shields.io/badge/@Albe21072000-0D9DE5)](https://github.com/Albe21072000) Alberto Biliotti (University of Florence)
* [![Static Badge](https://img.shields.io/badge/@weinmueller-0D9DE5)](https://github.com/weinmueller) Pascal Weinmüller (MTU Aero Engines) 
* [![Static Badge](https://img.shields.io/badge/@maartenhodz-0D9DE5)](https://github.com/maartenhodz) Maarten Hodzelmans (TU Eindhoven) 