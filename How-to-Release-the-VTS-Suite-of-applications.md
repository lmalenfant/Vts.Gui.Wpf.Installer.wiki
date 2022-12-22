## Release the VTS NuGet package, the MATLAB Interoperability, the MCCL Command-line and the WPF GUI

### VTS Repository changes
* Create a new branch for the release.
* Update NuGet packages in the solution.
* Update the version numbers in the Vts (Properties -> Package).
* Update the version in BuildTestRelease.ps1
* Update the version numbers in Vts.MonteCarlo.CommandLineApplication (Properties -> Package).
* Update the version numbers in Vts.MonteCarlo.PostProcessor (Properties -> Package).
* Add release notes to the project file.
* Run BuildTestRelease.ps1 on a Windows machine (this is required for the MATLAB interoperability).
* Verify the NuGet file created by the build. 
* Publish the new VTS package to NuGet.
* Commit the changes to the branch.
* Create a Pull Request and merge the release branch into master.
* Add a tag for the release Version_x.x
* Add a tag for the Monte Carlo release MC_x.x

### MATLAB Release
* Create a release from the commit with the updates, it should be the commit with the tag.
* Add the release notes to the release.
* Browse to the releases folder and upload the VTS_MATLAB_vX.X.XBeta.zip (X.X.X is the current version number).
* Publish the release.

### To update the MonteCarlo repository:
* Clone the MonteCarlo repository alongside the VTS repository.
* Copy the .git folder from the Vts.MonteCarlo folder into the VTS\src folder.
* In SourceTree open the git repository in VTS\src.
* In Source tree, discard the removal of the .gitignore file, this will eliminate the excluded files from the list.
* Highlight the other removed files (we need these) and discard them from the update, this will allow these files to stay in the repo.
* In Source tree, if there are any files that are untracked that are not needed in the repo, add them to the .gitignore file.
* The list should now include the .gitignore file (if there were changes) and any source files that changed in the main VTS repo for Vts.MonteCarlo.

### MCCL Repository changes
* Open the Vts.MonteCarlo.sln from the Vts\src folder.
* Create a new branch for the release.
* Update NuGet packages including the new VTS package.
* Update the version numbers in Vts.MonteCarlo.Application (Properties -> Package).
* Update the version numbers in Vts.MonteCarlo.PostProcessor.Application (Properties -> Package).
* Commit the changes to the branch.
* Create a Pull Request and merge the release branch into master.
* Add a tag for the release Version_x.x

### MCCL Release
* Create a release from the commit with the updates, it should be the commit with the tag.
* Add the release notes to the release.
* Browse to the releases folder and upload the 3 zip files (X.X.X is the current version number):
  * MC_vX.X.X_Linux_x64.zip
  * MC_vX.X.X_Mac_x64.zip
  * MC_vX.X.X_Win_x64.zip

### WPF Repository changes
* Clone the Installer repository alongside the Vts.Wpf.Gui repository.
* Open the Vts.Wpf.Gui project.
* Create a new branch for the release.
* Update NuGet packages including the new VTS package.
* Update the version number for the release.
* Rebuild the WhiteList version of the WPF GUI.
* Commit the changes to the branch.
* Create a Pull Request and merge the release branch into master.
* Add a tag for the release Version_x.x

### WPF Release
* Update the version number in the Installer project.
* Build the release.
* Create a release from the commit with the updates, it should be the commit with the tag.
* Add the release notes to the release.
* Browse to the Release folder in the Installer project.
* Upload the Vts.Gui.Wpf.Installer.msi file to the release.