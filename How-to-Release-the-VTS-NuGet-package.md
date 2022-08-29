# Create a New release for VTS and MCCL
## VTS Repo
* Update NuGet packages in the solution
* Update the Version numbers in the Vts (Properties -> Package)
* Update the Version in BuildTestRelease.ps1
* Update the version numbers in Vts.MonteCarlo.CommandLineApplication (Properties -> Package)
* Update the version numbers in Vts.MonteCarlo.PostProcessor (Properties -> Package)
* Run BuildTestRelease.ps1 on a Windows machine (this is required for the MATLAB interoperability)
* Add release notes to the project file, create the release. Publish the new VTS to NuGet.

## To update the MonteCarlo repository:
* Clone the MonteCarlo repository alongside the VTS repo.
* Copy the .git folder from the Vts.MonteCarlo folder into the VTS\src folder.
* In SourceTree open the git repository in VTS\src.
* In Source tree, discard the removal of the .gitignore file, this will eliminate the excluded files from the list.
* Highlight the other removed files (we need these) and discard them from the update, this will allow these files to stay in the repo.
* In Source tree, if there are any files that are untracked that are not needed in the repo, add them to the .gitignore file.
* The list should now include the .gitignore file (if there were changes) and any source files that changed in the main VTS repo for Vts.MonteCarlo.

## MCCL Repo
* Open the Vts.MonteCarlo.sln from the Vts\src folder
* Create a new branch for the release
* Update NuGet packages including the new VTS package
* Update the version numbers in Vts.MonteCarlo.Application (Properties -> Package)
* Update the version numbers in Vts.MonteCarlo.PostProcessor.Application (Properties -> Package)

## WPF Repo

