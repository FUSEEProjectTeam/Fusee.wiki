This article will give you an overview on how to develop with Fusee on Ubuntu 12.04 (Precise Pangolin). Other distributions might or might not work and haven't been tested yet. Please feel free to contact us if you receive any error messages.

## Mono and MonoDevelop

### Packages

This is probably the most convenient way to start with Fusee. It has been tested on Ubuntu 12.04 and should work without any problems. You'll need two packages:

- mono-complete
- monodevelop

To get mono 2.10.8.1 and MonoDevelop 3.0.3.2 on Ubuntu 12.04 via apt-get you can use the repository [badgerports](http://badgerports.org/). However, as mono 2.10.81 is too old to work with JSIL, you wouldn't be able to translate your source code to a web application. So you additionally need the [experimental mono 3.0 package](https://www.meebey.net/posts/mono_3.0_preview_debian_ubuntu_packages/) by meebey.

    sudo sh -c 'echo "deb http://badgerports.org precise main" >> /etc/apt/sources.list.d/mono.list'
    sudo sh -c 'echo "deb http://debian.meebey.net/experimental/mono /" >> /etc/apt/sources.list.d/mono.list'

    gpg --keyserver pgpkeys.mit.edu --recv 0E1FAD0C
    gpg --export --armor 0E1FAD0C | sudo apt-key add -

    sudo apt-get update
    sudo apt-get install mono-complete monodevelop 

Now you're ready to go.

### Sources

_Warning: Compiling from sources might fail. This hasn't been tested! Skip if you don't know what you're doing._

badgerports and meebey might be outdated. Install mono and MonoDevelop as shown above. Then update mono to the most recent version on [mono-project.com](http://download.mono-project.com/sources/mono/) or [GitHub](https://github.com/mono/mono) and restart. For more information check the official [README](https://github.com/mono/mono/blob/master/README).
    
_either: **mono-project.com**_ _(stable)_

    sudo -s
    apt-get install mono-complete bison automake autoconf make libtool gcc build-essential xorg-dev gettext

    cd /usr/local/src
    wget http://download.mono-project.com/sources/mono/mono-3.0.5.tar.bz2
    tar --bzip2 -xvf mono-3.0.5.tar.bz2

    cd mono-3.0.5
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