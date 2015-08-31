# Versioning

1. Update version numbers in ``RefactoringEssentials/RefactoringEssentials.version`` (values "*nuget_version*" and "*full_version*"). 
1. Update link to release notes in ``RefactoringEssentials/RefactoringEssentials.version`` (value "*release_notes_link*"). 
1. Update release notes in NuSpec template file ``RefactoringEssentials/RefactoringEssentials.tt``.
1. Regenerate all template output. In Visual Studio: *Build -> Transform All T4 Templates*
1. Rebuild solution.

# Release Build

We build the release binaries using AppVeyor. Our [AppVeyor build job](https://ci.appveyor.com/project/icsharpcode/refactoringessentials) automatically builds the *release* branch as soon as it's pushed to a certain submit in main repository. In opposite to *master* branch, which contains the latest development stage of source code, the *release* branch marks the code base of latest release.

1. Decide which submit the release has to be based on.
1. Push branch *release* in main repository to this submit.
1. Wait until AppVeyor build job has finished (it also runs all tests on this release).
1. Take artifacts of *release* build job (VSIX, analyzers NuGet package, library NuGet package) to upload them at appropriate places.