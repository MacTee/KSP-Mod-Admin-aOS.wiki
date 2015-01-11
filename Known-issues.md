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


* **Problem**: (LINUX) When I try to add a mod via URL from GitHub or other sites that uses https I get the following error:
```
[1] Error   : Error getting response stream (Write: The authentication or decryption has failed.): SendFailure
Exception: System.Net.WebException
Message: Error getting response stream (Write: The authentication or decryption has failed.): SendFailure
StackTrace:
  at System.Net.HttpWebRequest.EndGetResponse (IAsyncResult asyncResult) [0x00000] in <filename unknown>:0
  at System.Net.HttpWebRequest.GetResponse () [0x00000] in <filename unknown>:0
  at HtmlAgilityPack.HtmlWeb.Get (System.Uri uri, System.String method, System.String path, HtmlAgilityPack.HtmlDocument doc, IWebProxy proxy, ICredentials creds) [0x00000] in <filename unknown>:0
```
This occures cause of missing trusted certificates for https connections. Mono doesn't trust any https connection by default.
**Solution**: To solve this you could import the default certificates from mozilla (used for FireFox browser)
by:
"...
Use the mozroots.exe tool (included in Mono 1.1.10 and later) to download and install all Mozilla’s root certificates (i.e. the ones used in FireFox and other Mozilla’s softwares). It’s easier than finding a specific root but it’s also less granular to make a decision about which one(s) you install or not. ..."

**Reference:** [Mono Project FAQ - Security](http://www.mono-project.com/docs/faq/security/)