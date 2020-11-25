### What is DocFX
DocFX is an API documentation generator for .NET, which currently supports C#, VB and F#. It generates API reference documentation from triple-slash comments in your source code. It also allows you to use Markdown files to create additional topics such as tutorials and how-tos, and to customize the generated reference documentation. DocFX builds a static HTML website from your source code and Markdown files, which can be easily hosted on any web server (for example, github.io). Also, DocFX provides you the flexibility to customize the layout and style of your website through templates.

### Install DocFX
GitHub: download and unzip `docfx.zip` from https://github.com/dotnet/docfx/releases, extract it to a local folder, and add it to PATH so you can run it anywhere. 

NuGet: `nuget install docfx.console` docfx.exe is under folder docfx.console/tools/

### Edit the page
Cloning the website repository

All editing takes place in the src -> DocFX folder.

### Renew the API
insert the new Fusee version in the src folder

### Renew the wiki
Download https://github.com/FUSEEProjectTeam/GitHubWikiSidbarToDocFX

Add new entries to the wiki folder

Build GitHubWikiSidbarToDocFX by going into the folder and executing the dotnet build command

The EXE should now be found under bin -> Debug -> netcoreapp3.0

Insert the wiki _Sidebar.md into this folder and run the exe

toc.yml was created, check the toc.yml with https://yamlchecker.com/ if there are errors in it.

If everything is correct, add the toc.yml to the wiki folder as well.

### Change the CSS of the page
templates -> default -> styles edit the main.css

If you are looking for a specific class, the CSS class is found using the browser's inspector.

### Editing the content in the template
open templates -> default -> partials folder

here you can find all templates e.g. the footer or the navbar
these .partial are written in HTML and can be edited.

### Website build
In the root directory execute the build.cmd and let it run

Go to the docs folder and enter the docfx serve command

Page is now running locally under localhost: 8080

### Website push
If everything works and looks good, just push the website in the repository.

