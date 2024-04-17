## Compiling SkEditor is really easy!

1. Be sure to have the [.NET SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) installed.

2. Download [Git](https://git-scm.com/downloads).

3. Clone the repository. For example, to clone the dev branch, use the command: `git clone -b dev/dev https://github.com/SkEditorTeam/SkEditor.git`

4. Navigate to the cloned folder and enter the SkEditor directory: `cd SkEditor/SkEditor`

5. Run the `dotnet publish` command. You can find more information about the available command options [here](https://learn.microsoft.com/pl-pl/dotnet/core/tools/dotnet-publish).

6. You're done! The published files should be located in a folder like `bin\Release\net8.0\win-x64\publish`.