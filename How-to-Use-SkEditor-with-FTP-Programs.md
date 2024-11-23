# How to Use SkEditor with FTP Programs

This guide will show you how to set up SkEditor to work with FTP programs for editing remote files. While this guide focuses on WinSCP, you can also use alternatives like FileZilla.

## Prerequisites

- [WinSCP](https://winscp.net) (recommended) or [FileZilla](https://filezilla-project.org/)
- SkEditor installed :)

## Setup Instructions

1. **Launch WinSCP**
   - Open WinSCP on your computer

2. **Access Preferences**
   - Click on "View" in the top menu
   - Select "Preferences" from the dropdown menu
   
   ![Access preferences through the View menu](https://github.com/user-attachments/assets/6467c628-73f6-46bc-b60e-cf2c1da10383)

3. **Configure External Editor**
   - In the Preferences window, locate and select "Editors" from the left sidebar
   - Click the "Add" button
   
   ![Editors preferences page](https://github.com/user-attachments/assets/4884b9dc-e730-4c19-9fab-2424a5c8d996)

4. **Select SkEditor**
   - Choose "External editor" from the options
   - Click the "Browse" button next to the editor field
   - Navigate to and select `SkEditor.exe`
   - Default installation path: `C:\Program Files\SkEditor\SkEditor.exe`

5. **Configure File Associations**
   - In the "Editor autoselection" field, specify which files SkEditor should open
   - For Skript files only, enter: `*.sk`
   - Leave `*.*` to use SkEditor for all file types
   
   ![Editor configuration settings](https://github.com/user-attachments/assets/e45dc612-c948-4e83-a2ba-41e6796caf93)

6. **Finalize Setup**
   - Click "OK" to save the editor settings
   - Use the "Up" arrow button to move SkEditor to the top of the editors list
   - This ensures SkEditor is the default choice for specified file types

## Using SkEditor with WinSCP

Once configured, the integration works seamlessly:

1. Double-click any file in WinSCP to open it in SkEditor
2. Edit your file as needed
3. Save the file in SkEditor (`Ctrl + S`)
4. WinSCP will automatically upload the changes to the server