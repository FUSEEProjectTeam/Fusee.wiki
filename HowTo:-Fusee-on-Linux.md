This article will give you an overview on how to develop with Fusee on Ubuntu 12.04 or newer versions. Other distributions might or might not work and haven't been tested yet. Please feel free to contact us if you receive any error messages.

## Mono and MonoDevelop

### Packages

This is probably the most convenient way to start with Fusee. You'll need two packages: mono and monodevelop. Unfortunately, Xamarin only provides outdated packages. However, Timotheus Pokorra provides very recent packages on [his project site](https://build.opensuse.org/project/show/home:tpokorra:mono) on opensuse.org. If you don't know how to install those packages take a look at [this manual (mono)](http://software.opensuse.org/download/package?project=home:tpokorra:mono&package=mono-opt) and [this manual (monodevelop)](http://software.opensuse.org/download/package?project=home:tpokorra:mono&package=monodevelop-opt). Select your operating system and follow the instructions. Then, you're ready to go.

### Sources

_Warning: Compiling from sources might fail. This hasn't been tested! Skip if you don't know what you're doing._

badgerports and meebey might be outdated. Install mono and MonoDevelop as shown above. Then update mono to the most recent version on [mono-project.com](http://download.mono-project.com/sources/mono/) or [GitHub](https://github.com/mono/mono) and restart. For more information check the official [README](https://github.com/mono/mono/blob/master/README).
    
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

We recommend to install [Git](http://wiki.ubuntuusers.de/Git) and clone our Fusee repository and the submodule ([HowTo](https://github.com/FUSEEProjectTeam/Fusee/wiki/HOW-TO:-Get-the-project)). In MonoDevelop go to the settings and choose MSBuild/XBuild as the build tool. Then open Engine.sln and you're ready to go. If you don't know where to start, take a look at our HowTo.