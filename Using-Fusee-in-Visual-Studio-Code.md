# TLDR

Install .NET Core 3.0

```dotnet tool install -g Fusee.Tools.CmdLine```

```setx PATH %PATH%;%USERPROFILE%\.dotnet\tools```

```dotnet new -i Fusee.Template.dotnet```

```fusee install```

If you are on a HFU Pc run these commands every time you log onto a machine.

# Prerequisite
## .NET Core 3.0

Install the latest Version of .NET Core 3.0 (https://dotnet.microsoft.com/download/dotnet-core/3.0)

# Fusee command line tool
## Installing

`dotnet tool install -g Fusee.Tools.CmdLine`

On HFU Pcs you in addition have to `setx PATH %PATH%;%USERPROFILE%\.dotnet\tools`

## Uninstalling

`dotnet tool uninstall -g Fusee.Tools.CmdLine`

## Updating

Unfortunately dotnet doesn't provide an update command, so you have to uninstall and reinstall the tool.

## Usage

`fusee` and follow the help text.

# Visual Studio Code template
## Installing

`dotnet new -i Fusee.Template.dotnet`

## Uninstalling

`dotnet new -u Fusee.Template.dotnet`

## Updating
### Template package

Unfortunately dotnet doesn't provide an update command, so you have to uninstall and reinstall the template.

### Packages in a already deployed template

Run `dotnet add package Fusee.Desktop` in the same directory as the csproj file. You can optionally force it to use a certain version with the `--version` switch.
