<!-- references -->
[github]: https://github.com/gismo/gismo "G+Smo on GitHub"

## Obtaining the latest code
The latest code revision of **G+Smo** can be obtained from [GitHub][github].

The latest revision is available as a zip file:

**https://github.com/gismo/gismo/archive/stable.zip**

Compilation status: 
[![](https://api.travis-ci.org/gismo/gismo.png "travis-ci.org")](https://cdash.ricam.oeaw.ac.at/index.php?project=Gismo-stable)
[![](https://ci.appveyor.com/api/projects/status/0dh25a609umy45ln?svg=true "appveyor.com")](https://cdash.ricam.oeaw.ac.at/index.php?project=Gismo-stable)
[![](https://scan.coverity.com/projects/7344/badge.svg "coverity.com")](https://scan.coverity.com/projects/filiatra-gismo)

A better way to obtain the latest revision from [​GitHub][github] and additionally have the convinience to receive updates of the code is to use Git or SVN. 

On **Linux**/**macOS**, you may checkout the latest revision using
* Git: (recommend)
  ```
  git clone https://github.com/gismo/gismo.git
  ```
  or (using ssh)
  ```
  git clone git@github.com:gismo/gismo.git
  ```
* Subversion: 
  ```
  svn co https://github.com/gismo/gismo/trunk gismo
  ```
On **Windows**:
For git you can use [GitHub Windows client](https://windows.github.com) or any other client.
If you use subversion you may use the
[TortoiseSVN](http://tortoisesvn.net/downloads.html) client to check
out the repository, using the same URL as above. It is recommended
that during installation you choose to have the svn.exe available in
your PATH environmental variable.

If you are interested in a specific version of the library you can download zip files of [specific releases](https://github.com/gismo/gismo/releases).

After downloading the sources you can continue in the
**[[Compiling section|Compiling]]**.

## Docker images

Build status:
[![pipeline status](https://gitlab.tudelft.nl/gismo/gismo-docker/badges/master/pipeline.svg)](https://gitlab.tudelft.nl/gismo/gismo-docker/-/commits/master)

Docker images of **G+Smo** can be obtained from
https://hub.docker.com/r/mmoelle1/gismo. To install docker for your
platform (Windows, macOS, Linux, cloud platforms, etc.) follow the
instructions at [docker.com](https://docs.docker.com/get-started/).

Once you have Docker installed, you can run a G+Smo docker image by
executing the following command:

```bash
docker run --rm -ti mmoelle1/gismo:latest-ubuntu16.04-gcc5-release
```

This will download the docker image `gismo:latest-ubuntu16.04-gcc5-release`
from https://hub.docker.com/r/mmoelle1/gismo and start the
container. You will be logged in under username `gismo` with standard
password `gismo`. The `--rm` flag to the `docker run` command ensures
that the container is removed upon termination. The directory
`$HOME/gismo/build/bin` is added to the `PATH` variable so that
example and tutorial applications can be run directly, e.g.:

```bash
docker run --rm -ti mmoelle1/gismo:latest-ubuntu16.04-gcc5-release geometry_example
```

If you want to access data that is stored in a directory on your host
computer from within your Docker container you need to mount (`-v`)
the directory on your host computer when starting the Docker
container. Assume that you want to make your current working directory
on your host computer (`$(pwd)`) accessible under `/home/gismo/shared`
in the docker container you need start the docker image as follows:

```bash
docker run --rm -ti -v $(pwd):/home/gismo/shared mmoelle1/gismo:latest-ubuntu16.04-gcc5-release
```

It is also possible to mount a directory on your host computer to a
directory of the Docker container and make it the working (`-w`) so
that files generated inside the Docker container are accessible on
your host computer:
```bash
docker run --rm -ti -w/home/gismo/shared -v $(pwd):/home/gismo/shared mmoelle1/gismo:latest-ubuntu16.04-gcc5-release
```

The following docker images are built nightly:

* `latest-ubuntu16.04-clang3.8-[release|debug]` built with Clang 3.8 in release/debug mode with OpenMP disabled
* `latest-ubuntu16.04-gcc5-[release|debug]` built with GCC 5.x in release/debug mode with OpenMP enabled
* `latest-ubuntu18.04-clang6.0-cxx11-[release|debug]` built with Clang 6.0 using C++11 standard in release/debug mode with OpenMP disabled
* `latest-ubuntu18.04-gcc7-cxx11-[release|debug]` built with GCC 7.x using C++11 standard in release/debug mode with OpenMP enabled
* `latest-ubuntu20.04-clang10-cxx14-[release|debug]` built with Clang 10 using C++14 standard in release/debug mode with OpenMP disabled
* `latest-ubuntu20.04-gcc9-cxx14-[release|debug]` built with GCC 9.x using C++14 standard in release/debug mode with OpenMP enabled
* `latest-ubuntu16.04-gcc5-cxx11-trilinos-[release|debug]` built with GCC 5.x using C++11 standard in Release|Debug mode with OpenMP and MPI enabled and [Trilinos](http://trilinos.org) support
