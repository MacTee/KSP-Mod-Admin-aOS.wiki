# Known issues:
* **Problem**: After i start KSP MA i get the following error message:  
_"Unexpected runtime error: "An attempt was made to load an assembly from a network location which would have caused the assembly to be sandboxed...""_  
**Solution**: This happens when windows has flaged the files of KSP MA as a web download.  
You have to allow access to the following files _HtmlAgilityPack.dll, KerbalStuffReadOnly.dll, KSPModAdmin.Core.dll, Newtonsoft.Json.dll, SharpCompress.dll_ and _plugins/KSPModAdmin.Translation.Plugin.dll_ manualy by  
a. Right click the dll  
b. Chose properties  
c. Click "Unblock" and ok  
![](http://www.services.mactee.de/ksp/pics/File_Property_Dialog.png)  
d. Repeat the process with all DLLs.  
**Reference:** [StackOverflow article](http://stackoverflow.com/questions/15238714/net-local-assembly-load-failed-with-cas-policy).
