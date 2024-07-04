> [!NOTE]  
> The download links are currently hosted on my personal domain.  
> In the future, there will be a dedicated downloads website where you can easily access all the files.

## Installing .NET
Before you can use SkEditor, you'll need to install the [.NET 8.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).  
You **don't** need the SDK.

## Linux
Getting SkEditor up and running on Linux is straightforward - you just need the right ZIP archive.  

You can download the latest version [here](https://notro.me/resources/SkEditor-2.5.0-linux-x64.zip).  
Once downloaded, simply run the `SkEditor` file.

> [!IMPORTANT]  
> Due to Linux's... "unique nature", you might need to make the file executable first.  
> You can do this by running the command `chmod +x ./SkEditor` in your terminal.

## macOS

Setting up SkEditor on macOS is a bit more complicated, but don't worry - it's still manageable.

First, you'll need to determine whether you have an ARM or Intel-based Mac. You can find this information in the "About This Mac" window.

Next, download the appropriate file for your system:
- [ARM version](https://notro.me/resources/SkEditorMac-arm64.zip)
- [Intel version](https://notro.me/resources/SkEditorMac-intel.zip)

After extracting the archive, you'll have the SkEditor.app package.

When you first try to run it, macOS will tell you the app is "broken" and needs to be moved to the trash.
To fix this, open Terminal and run the following command:

```
xattr -d com.apple.quarantine ~/Downloads/SkEditor.app
```

After that, SkEditor should work without any issues.

## Need Help?

If you run into any problems or have questions, feel free to join our [Discord server](https://skeditordc.notro.me) for support.