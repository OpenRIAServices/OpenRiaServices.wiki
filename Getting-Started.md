# System Requirements for developing

## Visual Studio 2015

* Visual Studio 2015 (Update 3 recommended) with the following options
  * Windows and Web Development
  * Windows Web Developer Tools
  * Silverlight Developer Kit
  * Visual Studio Extensibility Tools
  * Microsoft SQL Server Data Tools
* .NET Core Tools Preview 2 for Visual Studio 2015 
Se link at bottom of https://github.com/dotnet/core/blob/master/release-notes/download-archives/1.0.1-preview2-download.md 
* SQL Server LocalDb (is probably installed by "Microsoft SQL Server Data Tools" option)

## Visual Studio 2017 - Partially supported

Note: This list might be incomplete ..

* Visual Studio 2017 with the following options
  * .NET desktop development
  * Visual Studio development
  * .NET Core cross platform development
  * Individual components
     * .NET Portable Library targeting pack
     * ASP.NET and web development tools
     * IIS Express
     * SQL Server Express 2016 Localdb
     * Entity Framework 6 tools
* Silverlight 5 SDK (must be manually installed, or via installing VS 2015 on same computer)

# Building the solution

Recommended approach is to use _Visual Studio 2015_ and open and build _RiaServices.sln_ 
Part of the projects (most) can be built using V_isual Studio 2017_ but then _RiaServices_VS2017.sln_ must be used.

The public assemblies are listed under the "_Framework_" solution folder.
Test are found under _Test _folder.

# Running Test

Before running tests the example databases must be setup

0.  You must use *Git LFS*, otherwise databasea backups will not be downloaded to your repository
1.  Run Setup-TestDatabases.ps1 in root to install databases locally
   * This requires that you have LocalDb installed (se system requirements above)
2. Compile all Test from within Visual Studio (whole solution or just Test folder)
3. Before executing the all Tests the "WebsiteFullTrust" project website must be running
   * Set it as startup project and choose "Run without debugging"
   * If debugging the tests from withing the "Test Explorer" then the website will most often be started automatically
4. Run test (for example via "Test Explorer" in visual studio)
  Sometimes some test projects dissapear in visual studio, then use the button in the "Test Explorer" 
to group the test by for example per class and then swithc back to group by Project and the 

# Current guideline for supported runtimes

The intention is to only support supported .Net platforms.
