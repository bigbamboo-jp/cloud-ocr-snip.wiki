## Build the application
Please install the SDK first.  
Version 6.0 or higher is required to build this project.  
https://dotnet.microsoft.com/download/dotnet
### When using Visual Studio
Visual Studio 2022 or a later version is required to build this project.  
You also need to select ".NET desktop development" in the workload selection during installation.  
https://visualstudio.microsoft.com/downloads/  
After the installation is complete, open the project file [Cloud OCR Snip.sln](https://github.com/bigbamboo-jp/cloud-ocr-snip/blob/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip.sln) and build.
### When using commands
Open a console and set the current directory to [the folder that contains the C# project file](https://github.com/bigbamboo-jp/cloud-ocr-snip/tree/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip).  
Execute the following command according to the type of build you want to perform in that folder.  
Debug build: dotnet build --configuration Debug  
Release build: dotnet build --configuration Release
## Build the installer
Please install Inno Setup first.  
https://jrsoftware.org/isdl.php  
Then copy the following files to [the folder that contains the Inno Setup Script](https://github.com/bigbamboo-jp/cloud-ocr-snip/tree/main).  
* .NET Desktop Runtime (x86)  
* .NET Desktop Runtime (x64)  

https://dotnet.microsoft.com/download/dotnet  
Then open the project file [installer_configuration.iss](https://github.com/bigbamboo-jp/cloud-ocr-snip/blob/main/installer_configuration.iss) and replace the above information about the project file with the information in the file you copied.  
Finally, "Compile" will generate the installer.
## Export icon image
The icon image project file can be opened with the paid software Affinity Designer.  
https://affinity.serif.com/designer/