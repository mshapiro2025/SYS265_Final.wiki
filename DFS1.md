# Milestone 2

<h2>Steps to Setup DFS Share in the Network</h2>

<h3>Enabling Server</h3>
<p>The first step to setting up DFS share is to enable the DFS role on your server. To do this:</p>
<ol>
	<li>Open the Server Manager</li>
	<li>Select Manage and then Add Roles and Features</li>
	<li>Choose Role-Based or feature-based installation and click next</li>
	<li>Select the appropriate server from the server pool and click next</li>
	<li>Select the DFS Namespaces role and click next</li>
	<li>Click Install</li>
	<li>Once the installation is complete, click Close</li>
</ol>

<h3>Configuring DFS Namespaces</h3>
<p>The next step is to configure the DFS namespace. A namespace is a logical view of the shared folders in the DFS. To configure DFS Namespaces:</p>
<ol>
	<li>Open the DFS Management console from the Server Manager</li>
	<li>Right-click on Namespaces and select New Namespace</li>
	<li>Enter a name for the namespace and click next</li>
	<li>Select the appropriate server to host the namespace and click next</li>
	<li>Select a domain-based namespace and click next</li>
	<li>Enter the namespace server and folder name and click next</li>
	<li>Click Create</li>
	<li>Once the namespace is created, right-click on it and select New Folder</li>
	<li>Enter a name for the folder and click next</li>
	<li>Enter the path to the shared folder and click next</li>
	<li>Click Create</li>
</ol>

<h3>Configuring DFS Replication Group</h3>
<p>DFS replication is used to keep the shared folders in sync across multiple servers. To configure DFS replication group:</p>
<ol>
	<li>Open the DFS Management console from the Server Manager</li>
	<li>Right-click on Replication and select New Replication Group</li>
	<li>Enter a name for the replication group and click next</li>
	<li>Select the appropriate server to host the replication group and click next</li>
	<li>Select the folders to be replicated and click next</li>
	<li>Select the replication topology and click next</li>
	<li>Enter the appropriate settings for replication schedule and bandwidth and click next</li>
	<li>Click Create</li>
</ol>

<h3>Configuring Software Repository</h3>
<p>A software repository is a shared folder on the DFS that contains software installers. To configure the software repository:</p>
<ol>
	<li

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