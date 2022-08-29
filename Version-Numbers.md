The version numbers for the VTS, MATLAB, MCCL and WPF will not always align.

We version using the following version structure:

**Major**.**Minor**.**Patch**

* We update the Major version number if there are breaking changes or we update the .NET Version.
* We update the Minor version when this is just an incremental release.
* We update the Patch version if we fix a bug (we don't usually use this number because our releases are usually incremental).

### Repositories & Versions
* The version of the VTS NuGet package is currently the same as the MATLAB package because they share a repository.
* The MCCL repository was separated from the VTS library and uses the current NuGet package so it has a different version than the VTS.
* The WPF GUI was also separated from the VTS library and uses the current NuGet page so it has a different version from both the VTS and the MCCL.

Note: The MCCL projects are still included in the VTS repository for debugging