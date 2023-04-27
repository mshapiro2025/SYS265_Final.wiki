# Milestone 2
<h1>Deploying Desktop Wallpaper using DFS (Distributed File System)</h1>

<h2>Step 1: Create a Shared Folder on the DFS Server</h2>
<p>Create a shared folder on the DFS server that will contain the desktop wallpaper file.</p>

<h2>Step 2: Add the Desktop Wallpaper File to the Shared Folder</h2>
<p>Add the desktop wallpaper file to the shared folder on the DFS server. Ensure that the file has the appropriate permissions to be accessed by the domain users.</p>

<h2>Step 3: Create a GPO (Group Policy Object)</h2>
<p>Create a new GPO in the Group Policy Management Console (GPMC) by right-clicking on the domain and selecting "Create a GPO in this domain, and link it here". Alternatively, you can create a group policy object and later use the option "Link an existing GPO".</p>

<h2>Step 4: Edit the GPO</h2>
<p>Right-click on the newly created GPO and select "Edit" to open the Group Policy Management Editor.</p>

<h2>Step 5: Configure the Desktop Wallpaper Settings in the GPO</h2>
<p>In the Group Policy Management Editor, expand "User Configuration", "Policies", "Administrative Templates", "Desktop", and then click on "Desktop". In the details pane, double-click on "Desktop Wallpaper".</p>

<h2>Step 6: Enable the Desktop Wallpaper Setting</h2>
<p>To enable the desktop wallpaper setting, click on "Enabled". Set the wallpaper name to the UNC path of the shared folder on the DFS server where the desktop wallpaper file is located.</p>

## SSH Configuration
* Configuration is [here](https://github.com/mshapiro2025/SYS265_Final/wiki/MGMT2#windows-machines)