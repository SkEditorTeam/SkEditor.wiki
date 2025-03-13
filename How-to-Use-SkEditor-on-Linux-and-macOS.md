## Installing .NET
> [!IMPORTANT]
> Before you can use SkEditor, you'll **need** to install the [.NET 8.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).  
> You **don't** need the SDK.  
> Without it, SkEditor **won't** run!

## Linux
Getting SkEditor up and running on Linux is straightforward - you just need the right ZIP archive.  

You can download the latest version from the [latest release](https://github.com/SkEditorTeam/SkEditor/releases/latest) page.
Once downloaded, set the file to an executable (`chmod +x ./SkEditor`). Then, you can simply run the `SkEditor` file.

In the future, SkEditor will probably be added to some Linux package managers.

## macOS

Setting up SkEditor on macOS is a bit more complicated, but don't worry - it's still manageable.

First, you'll need to determine whether you have an ARM or Intel-based Mac. You can find this information in the "About This Mac" window.

Next, download the appropriate file for your system in the [latest release](https://github.com/SkEditorTeam/SkEditor/releases/latest) page. Choose `x64` for Intel and `arm64` for ARM.

After extracting the archive, you'll have the SkEditor.app package.

When you first try to run it, macOS will tell you the app is "broken" and needs to be moved to the trash.
To fix this, open Terminal and run the following command:

```
xattr -d com.apple.quarantine ~/Downloads/SkEditor.app
```

After that, SkEditor should work without any issues.

## Need Help?

If you run into any problems or have questions, feel free to join our [Discord server](https://skeditordc.notro.me) for support.