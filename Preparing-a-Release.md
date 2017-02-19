# Versioning

Starting with release 4.2 we are using following versioning scheme:

For a version X.Y.Z

- Even minor number Y: Official stable release (like 4.2, 4.4 etc.)
- Odd minor number Y: Development build, usually [automatically pushed](https://github.com/icsharpcode/RefactoringEssentials/wiki/Build-Automation-to-vsixgallery.com) to [VSIX Gallery](http://vsixgallery.com/extension/NR6Pack.Refactorings.Vsix..cd27e59b-5c56-4238-8931-c9bb745a7a7f/). Example: 4.3.x are the development builds after official 4.2 release, finally forming the next 4.4 release in future.

Steps to update the version in solution:

1. Update version numbers in ``RefactoringEssentials/RefactoringEssentials.version`` (values "*nuget_version*" and "*full_version*"). 
1. Update link to release notes in ``RefactoringEssentials/RefactoringEssentials.version`` (value "*release_notes_link*"). 
1. ~~Update release notes in NuSpec template file ``RefactoringEssentials/RefactoringEssentials.tt``.~~
1. Regenerate all template output. In Visual Studio: *Build -> Transform All T4 Templates*
1. Rebuild solution.

# Release Build

We build the release binaries using AppVeyor. Our [AppVeyor build job](https://ci.appveyor.com/project/icsharpcode/refactoringessentials) automatically builds the *release* branch as soon as it's pushed to a certain submit in main repository. In opposite to *master* branch, which contains the latest development stage of source code, the *release* branch marks the code base of latest release.

1. Decide which submit the release has to be based on and merge everything up to it to *release* branch.
1. Update the solution's version number (as previously explained in **Versioning**) and submit the changes made by template generation.
1. Push branch *release* to main repository.
1. Wait until AppVeyor build job has finished (it also runs all tests on this release).
1. Take artifacts of *release* build job (VSIX, analyzers NuGet package, library NuGet package) to upload them at appropriate places.
1. Checkout *master* branch again.
1. Update the solution's version to the next development build version (example: 4.3 after having released 4.2), submit the changed files.
1. Push *master* branch to main repository.