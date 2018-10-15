## Ubuntu/Debian repository

**G+Smo** is now [https://launchpad.net/g+smo available on Launchpad] for Ubuntu/Debian.

  * To install the library from the [PPA](https://launchpad.net/~g+smo/+archive/ubuntu/upstream upstream) on **Ubuntu** type:

    ```bash
    sudo add-apt-repository ppa:g+smo/upstream
    sudo apt-get update
    sudo apt-get install gismo
    ```

  * On **Debian** you can install the package by:
    ```bash
    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key 539A16962C34F771
    sudo echo "deb http://ppa.launchpad.net/g+smo/upstream/ubuntu trusty main" >> /etc/apt/sources.list
    sudo apt-get update
    sudo apt-get install libgismo
    ```

After the initial installation, you can update the library to the latest revision using 
```bash
sudo apt-get install --only-upgrade gismo
```

## OpenSuse Linux

The G+Smo upstream source code is mirrored in the [OpenSuse build service](https://build.opensuse.org/package/show/home:filiatra/gismo).

* You can install via Yast (1-click install) from [OpenSuse software](https://software.opensuse.org/package/libgismo).
  Periodically we update the package in the [Science software repository](https://en.opensuse.org/Portal:Science). 

* Using zypper (eg. for installing from Science repo on OpenSuse 13.1):
    ```bash
    sudo zypper ar -f http://download.opensuse.org/repositories/science/openSUSE_13.1/ Science
    sudo zypper update
    sudo zypper install gismo
    ```

## Gentoo Linux
**G+Smo** is now available in [the science overlay](https://gitweb.gentoo.org/proj/sci.git/tree/sci-mathematics/gismo) for Gentoo Linux.

  * To install the library from the science overlay on **Gentoo** type:
    ```bash
    sudo emerge layman
    sudo layman -a science
    sudo echo "sci-mathematics/gismo ~amd64" >> /etc/portage/package.keywords
    sudo emerge sci-mathematics/gismo
    ```