[data]:https://github.com/gismo/data
[gsUnitTest]:https://github.com/gismo/gsUnitTest
[unsupported]:https://github.com/gismo/unsupported
[motor]:https://github.com/gismo/motor
[gsElasticity]:https://github.com/gismo/gsElasticity
[gsExaStencils]:https://github.com/gismo/gsExaStencils
[gsCompFlow]:https://github.com/gismo/gsCompFlow

Gismo itself has at the moment 1 superproject with 6 submodules that can be found under extensions.

The superproject, called gismo-stable (or short gismo) is under https://github.com/gismo/gismo

The 6 submodules, that are mainly private and only reachable for allowed users, are:
* [unsupported]
* [motor]
* [gsUnitTest]
* [gsElasticity]
* [gsExaStencils]
* [gsCompFlow]

With `cmake . -DGISMO_<submodule>=ON` one can include them into the project.

* `-DGISMO_UNSUPPORTED=ON`
* `-DGISMO_MOTOR=ON`
* `-DGISMO_ELASTICITY=ON`
* `-DGISMO_EXASTENCILS=ON`
* `-DGISMO_COMPFLOW=ON`

> Note: we may plan that all extension will be switchable in this way - regardless of submodule or not.

### Folder structure
##### Gismo
```
gismo                      build with `make gismo`
├── cmake                    CMake scripts
├── deploy                   Base example how to use gismo in own code
├── doc                      Doxygen files, build with `make doc`
│   ├── figs                   Pictures for Doxygen
│   └── snippets               Doxygen code snippets, build with `make doc-snippets`
├── examples                 Examples, build with `make examples`
├── extensions               Optional additional features that can be compiled along G+Smo
│   ├── ...
│   ├── gsCompFlow             gsCompFlow submodule
│   ├── gsElasticity           gsElasticity submodule
│   ├── gsExaStencils          gsExaStencils submodule
│   ├── gsUnitTest             gsUnitTest submodule
│   ├── motor                  motor submodule
│   └── unsupported            unsupported submodule
├── external                 External , none gismo code - like Eigen
│   └── ...
├── filedata                 Data files that G+Smo can read and write (most XML, some STL)
│   └── ...                    Note: will be moved to https://github.com/gismo/data
├── optional
├── plugins                  Plugins for G+Smo, build with `make plugins`
│   └── ...
├── src                      The G+Smo source code
│   ├── gsAssembler
│   ├── gsCore
│   ├── gsHSplines
│   ├── gsIO
│   ├── gsMatrix
│   ├── gsModeling
│   ├── gsMpi
│   ├── gsMultiGrid
│   ├── gsNurbs
│   ├── gsPde
│   ├── gsSolver
│   ├── gsTensor
│   ├── gsUtils
│   └── misc
└── unittests                Unittests, build with `make unittests`
```

### Build structure
There are 6 main build targets with some dependencies:
```
gismo
├── examples
├── plugins
├── unittests
├── doc
└── doc-snippets
```
