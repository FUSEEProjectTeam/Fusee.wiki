This article will give you an overview on how to develop with Fusee on Ubuntu 12.04 (Precise Pangolin). Other distributions might or might not work and haven't been tested yet. Please feel free to contact us if you receive any error messages.

## Mono and MonoDevelop

### Packages

You'll need these two packages:

- mono-complete
- monodevelop

_**badgerports**_

This is probably the most convenient way to start with Fusee. These packages have been tested on Ubuntu 12.04 and they should work without any problems. To get mono 2.10.8.1 and MonoDevelop 3.0.3.2 on Ubuntu 12.04 via apt-get take a look at [badgerports](http://badgerports.org/), then use:

``sudo apt-get install mono-complete monodevelop``

_**meebey**_

A more recent version of mono (3.0) is available with [these preview packages](https://www.meebey.net/posts/mono_3.0_preview_debian_ubuntu_packages/). Add this line to your /etc/apt/sources.list:

``deb http://debian.meebey.net/experimental/mono /``

Then use:

``sudo apt-get update``

``sudo apt-get install mono-complete``

However, you'll still need MonoDevelop from badgerports (see above).
### Sources

badgerports and meebey might be outdated. You can use [this script](https://github.com/firegrass/mono-installer-script/blob/master/mono_build.sh) by Patrick McEvoy to fetch all necessary sources with [Git](http://wiki.ubuntuusers.de/Git) and to build the most recent version of mono and MonoDevelop. Download the script, then use:

``./mono_build.sh -v master -a``

_Warning: Building from sources will probably fail. This hasn't been tested! You shouldn't do that if you don't know what you're doing._

## Fusee

We recommend to install [Git](http://wiki.ubuntuusers.de/Git) and clone our Fusee repository and the submodule ([HowTo](https://github.com/FUSEEProjectTeam/Fusee/wiki/HOW-TO:-Get-the-project)). In MonoDevelop go to the settings and choose MSBuild/XBuild as the build tool. Then open Engine.sln and you're ready to go. If you don't know where to start, take a look at our HowTo.

### Limitations

Unfortunately, it's not possible to use JSIL for translating your source to a web application yet.

