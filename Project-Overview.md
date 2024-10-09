# Project Overview

CuraLE uses a number of repositories where parts of our source code are separated, in order to get a cleaner architecture. Those repositories are:

## [CuraLE]

![CuraLE Conan]
![CuraLE Test]
![CuraLE License]

[CuraLE] is the main repository for the front-end of Cura LulzBot Edition. This contains:

- all of the business logic for the front-end, including the specific types of profiles that are available
- the concept of 3D printers and materials
- specific tools for handling 3D printed models
- pretty much all of the GUI

## [UraniumLE]

![UraniumLE Conan]
![UraniumLE Test]
![UraniumLE License]

[UraniumLE] is the underlying framework the CuraLE repository is built on. [UraniumLE] is a framework for desktop applications that handle 3D models. It has a separate back-end. This provides CuraLE with:

- a basic GUI framework ([Qt])
- a 3D scene, a rendering system
- a plug-in system
- a system for stacked profiles that change settings.

## [CuraEngineLE]

![CuraEngineLE Conan]
![CuraEngineLE Test]
![CuraEngineLE License]

[CuraEngineLE] is the slicer used by Cura in the background. This does the actual process that converts 3D models into a toolpath for the printer.

## [libArcusLE]

![libArcusLE Conan]
![libArcusLE License]

[libArcusLE] handles the communication to CuraEngineLE. It is a small library that wraps around [Protobuf] in order to make it run over a local socket.

## Others

There are also a number of repositories under our control that are not integral parts of CuraLE's architecture, but more like separated side-gigs:

### [libSavitarLE]

![libSavitarLE Conan]
![libSavitarLE Test]
![libSavitarLE License]

Used for loading and writing 3MF files.

### [libCharonLE] (Not Currently Used)

![libCharonLE License]

Used for loading and writing UFP files. (**Not currently used by LulzBot Edition**)

### [CuraLEBinaryData]

![CuraLEBinaryData Conan]
![CuraLEBinaryData License]

Contains pre-compiled parts to make the build system a bit simpler. This holds things which would require considerable tooling to build automatically like:

- the machine-readable translation files
- the Marlin builds for firmware updates

### [CuraLE_Resources]

![CuraLE_Resources Conan]
![CuraLE_Resources License]

Stores LulzBot specific resources files, mostly consisting of printer definitions and quality profiles. This is seperated out from CuraLE and combined during the build process in order to make merging upstream changes from UltiMaker a little less tedious since we don't use non-LulzBot printer definitions.

### [FDM_MaterialsLE]

![FDM_MaterialsLE Conan]
![FDM_MaterialsLE Validate]
![FDM_MaterialsLE License]

Stores Material profiles. This is separated out and combined in our build process for the same reason as [CuraLE_Resources]. The materials are in a seperate independent repo for sole reason that UltiMaker has it set up this way as well.

## Interplay

At a very high level, Curale's repositories interconnect as follows:

![Overview of interplay between repositories][Interplay]

<!--------------------------Repos------------------------------>

[CuraEngineLE]: https://github.com/lulzbot3d/CuraEngineLE
[CuraLE]: https://github.com/lulzbot3d/CuraLE
[CuraLEBinaryData]: https://github.com/lulzbot3d/CuraLEBinaryData
[CuraLE_Resources]: https://github.com/lulzbot3d/CuraLE_Resources
[FDM_MaterialsLE]: https://github.com/lulzbot3d/FDM_Materials
[libArcusLE]: https://github.com/lulzbot3d/libArcusLE
[libCharonLE]: https://github.com/lulzbot3d/libCharonLE
[libSavitarLE]: https://github.com/lulzbot3d/libSavitarLE
[UraniumLE]: https://github.com/lulzbot3d/UraniumLE

<!---------------------External Apps--------------------------->

[Qt]: https://www.qt.io/
[Protobuf]: https://developers.google.com/protocol-buffers/

<!--------------------------Badges----------------------------->

[CuraEngineLE Conan]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/CuraEngineLE/conan-package.yml?style=for-the-badge&logoColor=white&logo=Conan&label=Conan%20Package
[CuraEngineLE Test]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/CuraEngineLE/unit-test.yml?style=for-the-badge&logoColor=white&logo=Codacy&label=Unit%20Test
[CuraEngineLE License]: https://img.shields.io/github/license/lulzbot3d/CuraEngineLE?style=for-the-badge&logoColor=white&logo=GNU

[CuraLE Conan]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/CuraLE/conan-package.yml?branch=main&style=for-the-badge&logoColor=white&logo=Conan&label=Conan%20Package
[CuraLE Test]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/CuraLE/unit-test.yml?branch=main&style=for-the-badge&logoColor=white&logo=Codacy&label=Unit%20Test
[CuraLE License]: https://img.shields.io/github/license/lulzbot3d/CuraLE?style=for-the-badge&logoColor=white&logo=GNU

[CuraLEBinaryData Conan]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/CuraLEBinaryData/conan-package.yml?branch=main&style=for-the-badge&logoColor=white&logo=Conan&label=Conan%20Package
[CuraLEBinaryData License]: https://img.shields.io/github/license/lulzbot3d/CuraLEBinaryData?style=for-the-badge&logoColor=white&logo=GNU

[CuraLE_Resources Conan]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/CuraLE_Resources/conan-package.yml?branch=main&style=for-the-badge&logoColor=white&logo=Conan&label=Conan%20Package
[CuraLE_Resources License]: https://img.shields.io/github/license/lulzbot3d/CuraLE_Resources?style=for-the-badge&logoColor=white&logo=GNU

[FDM_MaterialsLE Conan]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/FDM_MaterialsLE/conan-package.yml?branch=main&style=for-the-badge&logoColor=white&logo=Conan&label=Conan%20Package
[FDM_MaterialsLE Validate]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/FDM_MaterialsLE/check-validate-profiles.yml?branch=main&style=for-the-badge&logoColor=white&logo=github&label=Validation
[FDM_MaterialsLE License]: https://img.shields.io/github/license/lulzbot3d/FDM_MaterialsLE?style=for-the-badge&logoColor=white&logo=creativecommons

[libArcusLE Conan]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/libArcusLE/conan-package.yml?branch=main&style=for-the-badge&logoColor=white&logo=Conan&label=Conan%20Package
[libArcusLE License]: https://img.shields.io/github/license/lulzbot3d/libArcusLE?style=for-the-badge&logoColor=white&logo=GNU

[libCharonLE License]: https://img.shields.io/github/license/lulzbot3d/libCharonLE?style=for-the-badge&logoColor=white&logo=GNU

[libSavitarLE Conan]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/libSavitarLE/conan-package.yml?branch=main&style=for-the-badge&logoColor=white&logo=Conan&label=Conan%20Package
[libSavitarLE Test]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/libSavitarLE/unit-test.yml?branch=main&style=for-the-badge&logoColor=white&logo=Conan&label=Unit%20Test
[libSavitarLE License]: https://img.shields.io/github/license/lulzbot3d/libSavitarLE?style=for-the-badge&logoColor=white&logo=GNU

[UraniumLE Conan]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/UraniumLE/conan-package.yml?style=for-the-badge&logoColor=white&logo=Conan&label=Conan%20Package
[UraniumLE Test]: https://img.shields.io/github/actions/workflow/status/lulzbot3d/UraniumLE/unit-test.yml?style=for-the-badge&logoColor=white&logo=Codacy&label=Unit%20Test
[UraniumLE License]: https://img.shields.io/github/license/lulzbot3d/UraniumLE?style=for-the-badge&logoColor=white&logo=GNU

<!------------------------Images-------------------------------->

[Interplay]: https://raw.githubusercontent.com/wiki/Ultimaker/Cura/Resources/repositories.svg
