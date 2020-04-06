  > ⚠️ **Pre-Release Content**

## **[Prerequisites]**   
TBD

## Installing the Blender Add-on

The FUSEE Blender Add-on is part of the FUSEE commmand line tool (`fusee.exe`). The FUSEE command line tool is available as a dotnet tool. To donload and install dotnet tools the latest version of the dotnet framework is required. Thus, to install the FUSEE Blender Add-on:

1. Make sure Blender (v2.82 or higher) is installed at its default installation directory

2. Download and install the latest version of .NET Core (version 3.0 or higher):
   https://dotnet.microsoft.com/download

3. Open a command terminal window (shell) and dwonload and install the FUSEE command line tool by typing
   ```
   dotnet tool install -g Fusee.Tools.CmdLine
   ```

4. Advise the FUSEE command line tool (fusee.exe) to identify your Blender installation and copy the necessary Add-on files to the Blender installation location by typing 
   ```
   fusee install -b
   ```

5. In Blender activate the export Add-on by going to Edit → Preferences → Add-ons Tab → Testing category and checking [☑ Import-Export: .fus format]

As a result you should see the [FUS (.fus)] entry in Blender's File → Export menu.




> 💡 **Note:** Bla bla 

 > 👷 **Developer** Bla Bla 
