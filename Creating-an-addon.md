### Creating a project
1. To begin, you need to have Visual Studio ready for .NET development.
2. Click on the "Create new project" button and select "Class library" for .NET.
3. Give your project a name and click "Next".
4. In the next window, make sure to select .NET 8.0
5. Lastly, click the "Create" button to finish.

### Adding SkEditor API from Nuget
1. Right click the project in `Solution Explorer` and click `Manage Nuget Packages`.
2. Search for `SkEditor` and install it.

### Writing the Code
Now you're set to write some code.
Start by ensuring your main class inherits from IAddon from the `SkEditor.API` namespace. Then, implement the Name and Version string fields, along with the OnEnable method.

Here's an example class for reference:
```csharp
using SkEditor.API;

namespace TestAddon;

public class TestAddon : IAddon
{
    public string Name => "TestAddon";

    public string Version => "1.0.0";

    public void OnEnable()
    {
        ApiVault.Get().ShowMessage("Enabled!", "TestAddon enabled!");
    }
}
```

### Using the Addon
To use your addon:
1. Right click the project in `Solution Explorer` and click `Pack`.
2. Copy `YourAddonName.dll` from `YourProjectName\bin\Debug\net8.0`
3. And paste it into `%appdata%\SkEditor\Addons`