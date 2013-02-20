_[WARNING. This is work in progress. Some or all of the content might be incomplete.]_

This article will give you an overview on how to develop with Fusee on Ubuntu 12.04 (Precise Pangolin). Other distributions might or might not work and haven't been tested yet.

## Required packages

You will need these two packages:

- mono-complete
- monodevelop

To get them via apt-get take a look at [badgerports](http://badgerports.org/) first, then use:

``sudo apt-get install mono-complete monodevelop``

## Fusee

We recommend to install [Git](http://wiki.ubuntuusers.de/Git) and clone our Fusee repository and the submodule ([HowTo](https://github.com/FUSEEProjectTeam/Fusee/wiki/HOW-TO:-Get-the-project)). In MonoDevelop go to the settings and choose MSBuild/XBuild as the build tool. Then open Engine.sln and you're ready to go. If you don't know where to start, take a look at our HowTo.

## Limitations

Unfortunately, it's not possible to use JSIL for translating your source to a web application yet.

