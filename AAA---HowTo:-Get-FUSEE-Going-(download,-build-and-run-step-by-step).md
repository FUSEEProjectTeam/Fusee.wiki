# Get FUSEE going

1. Install any Visual Studio 2013 license (except for Express - will NOT work)

1. Sign up for GitHub (https://github.com/ - it's free)

1. Install GitHub for Windows (https://windows.github.com/ - free as well)

1. Go to https://github.com/FUSEEProjectTeam/Fusee

1. "Clone in Desktop" (if you are going to contribute) or "Fork" (if you want your own FUSEE project based on the original) 

1. Open GitHub for Windows, Sign In, and select the FUSEE project

1. Make sure the "develop_lh" branch is selected

1. In the "Tools and options (gear icon)" menu select "Open Git Shell"

1. type "git submodule update" and hit enter

1. In the "Tools and options (gear icon)" menu select "Open in Explorer"

1. In Explorer double-click on "Engine.sln" -> Visual Studion opens

1. In Visual Studio open "Configuraition Manger" and select either "Debug - x86" (fast build, no browser-cross-compilation) or "Debug+Web - x86 (additionally yields browser-enabled html-apps, build might take very long). 

1. Build the entire solution. If the build does not succeed at first try, build again.

1. In "Solution Explorer" select one of the "Examples" (e.g. CubeAndTiles), right-click on the project and select "Set as StartUp Project" from the context menu.

1. Start Debugging to run the selected example. Try other examples as well.
