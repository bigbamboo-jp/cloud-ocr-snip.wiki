## Build the application
Please install the SDK first.  
Version 8.0 or higher is required to build this project.  
[https://dotnet.microsoft.com/download/dotnet](https://dotnet.microsoft.com/download/dotnet)
### When using Visual Studio
Visual Studio 2022 or a later version is required to build this project.  
You also need to select ".NET desktop development" in the workload selection during installation.  
[https://visualstudio.microsoft.com/downloads/](https://visualstudio.microsoft.com/downloads/)  
After the installation is complete, open the project file "[Cloud OCR Snip.sln](https://github.com/bigbamboo-jp/cloud-ocr-snip/blob/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip.sln)" and publish it.
### When using commands
Open a console and set the current directory to the [folder that contains the C# project file](https://github.com/bigbamboo-jp/cloud-ocr-snip/tree/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip).  
Then publish it by running the following command:  
```
dotnet publish /p:PublishProfile="Properties\PublishProfiles\FolderProfile.pubxml"
```
## Compile the installer
Please install Inno Setup first.  
[https://jrsoftware.org/isdl.php](https://jrsoftware.org/isdl.php)  
After the installation is complete, open the installer configuration file that you will create and compile it.
## Export the icon
icon image project files can be opened with the paid software "Affinity Designer 2".  
[https://affinity.serif.com/designer/](https://affinity.serif.com/designer/)