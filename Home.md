# notarytool on Catalina

`notarytool`, the new tool that replaces `altool` is distributed as part of **Command_Line_Tools_for_Xcode_13**. The installer for this product requires macOS 11 Big Sur. You can't run the installer on Catalina. It was only possible to install it on Catalina during beta. IF you don't have `notarytool` on Catalina, you have a problem.

<img width="622" alt="" src="https://user-images.githubusercontent.com/1725068/204773096-722c4326-f1a2-4b09-a345-b004ad5cfa6f.png">

However you can extract the SDK out of Command Line Tools.pkg. 

https://developer.apple.com/forums/thread/712665

First, copy the .pkg out of the .dmg.

<img width="341" alt="" src="https://user-images.githubusercontent.com/1725068/204774236-a4b67d0b-ed8d-4230-a84f-cf5b59aee687.png">

<img width="338" alt="" src="https://user-images.githubusercontent.com/1725068/204774285-6c79ebd4-fb9e-4103-8959-672e17a10434.png">

Next, fully extract the .pkg using the CLI

```
 pkgutil --expand-full Command\ Line\ Tools.pkg Command\ Line\ Tools
```

Now right-click on CLTools_Executables.pkg to open package content.

Find 

* CLTools_Executables.pkg/Payload/Library/Developer/CommandLineTools/usr/bin/notarytool

and move it to 

* /Library/Developer/CommandLineTools/usr/bin/notarytool

Now Xcode can find `notarytool`

```
xcrun --find notarytool
```

The tool is compatible with Catalina. However you need to execute it directly, not via `xcrun`, because `xcrun` checks the OS version.