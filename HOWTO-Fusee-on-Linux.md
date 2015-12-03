#WARNING
This page is outdated. Currently Linux is not supported as a build-/development-platform. However, we want to enable FUSEE standalone applications to work under Linux. 

***

This article will give you an overview on how to develop with Fusee on Ubuntu 12.04 or newer versions. Other distributions might or might not work and haven't been tested yet. Please feel free to contact us if you receive any error messages.

## Mono and MonoDevelop

### Packages

This is probably the most convenient way to start with Fusee. You'll need two packages: mono and monodevelop. You can get these packages from [Timotheus Pokorra's project site](https://build.opensuse.org/project/show/home:tpokorra:mono) on opensuse.org. Here is an example for Ubuntu 13.10:

    sudo sh -c "echo 'deb http://download.opensuse.org/repositories/home:/tpokorra:/mono/xUbuntu_13.10/ /' >> /etc/apt/sources.list.d/monodevelop-opt.list"

    wget http://download.opensuse.org/repositories/home:tpokorra:mono/xUbuntu_13.10/Release.key
    sudo apt-key add - < Release.key  

    sudo apt-get update
    sudo apt-get install mono-opt
    sudo apt-get install monodevelop-opt

    echo "alias mono='/opt/mono/bin/mono'" >> ~/.bashrc
    echo "alias monodevelop='monodevelop-opt'" >> ~/.bashrc

    . ~/.bashrc

Then, you can start MonoDevelop (type "monodevelop" into the terminal) or try one of our example applications (type "mono Fusee.Example.*" into the terminal). Have fun!

### Sources

_Warning: Compiling from sources might fail. This hasn't been tested! Skip if you don't know what you're doing._

Public repositories might be outdated. Install mono and MonoDevelop from the official repositories (_apt-get install mono-runtime && apt-get install monodevelop_). Then, update mono to the most recent version available on [mono-project.com](http://download.mono-project.com/sources/mono/) or [GitHub](https://github.com/mono/mono) and restart. For more information check the official [README](https://github.com/mono/mono/blob/master/README).
    
_either: **mono-project.com**_ _(stable)_

    sudo -s
    apt-get install mono-complete bison automake autoconf make libtool gcc build-essential xorg-dev gettext

    cd /usr/local/src
    wget http://download.mono-project.com/sources/mono/mono-3.2.8.tar.bz2
    tar --bzip2 -xvf mono-3.2.8.tar.bz2

    cd mono-3.2.8
    ./configure --prefix=`pkg-config --variable=prefix mono`
    make && make install

_or: **GitHub**_ _(unstable)_

    sudo -s
    apt-get install mono-complete bison automake autoconf make libtool gcc build-essential xorg-dev gettext git

    cd /usr/local/src
    git clone https://github.com/mono/mono.git mono-master

    cd mono-master
    ./autogen.sh --prefix=`pkg-config --variable=prefix mono`
    make && make install

Updating MonoDevelop is possible but too complex for this article. If you're still interested, take a look at MonoDevelop on [mono-project.com](http://download.mono-project.com/sources/monodevelop/) or on [GitHub](https://github.com/mono/monodevelop.git) and at the required dependencies [gnome-sharp](https://github.com/mono/gnome-sharp) and [gtk-sharp](https://github.com/mono/gtk-sharp).

## Fusee

We recommend to install [Git](http://wiki.ubuntuusers.de/Git) and clone our Fusee repository and the submodule ([HowTo](https://github.com/FUSEEProjectTeam/Fusee/wiki/HOW-TO:-Get-the-project)). Then, open Engine.sln from FUSEE's main directory in MonoDevelop and you're ready to go. If you don't know where to start, take a look at our other tutorials.