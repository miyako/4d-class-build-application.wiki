# notarytool on Catalina

`notarytool`, the new tool that replaces `altool` is distributed as part of **Command_Line_Tools_for_Xcode_13**. The installer for this product requires macOS 11 Big Sur (it was possible to install it on Catalina during beta). You can't run the installer on Catalina.

<img width="622" alt="" src="https://user-images.githubusercontent.com/1725068/204773096-722c4326-f1a2-4b09-a345-b004ad5cfa6f.png">

however you can extract the SDK out of Command Line Tools.pkg. 

first, copy the .pkg out of the .dmg.


next, fully extract the .pkg using the CLI

```
 pkgutil --expand-full Command\ Line\ Tools.pkg Command\ Line\ Tools
```

