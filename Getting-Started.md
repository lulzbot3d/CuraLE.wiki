# Getting Started

The instructions on this page will get you started developing CuraLE.

:warning: UltiMaker is currently in the process of migrating all their workflows for Cura and its related repositories in order to use Conan V2 instead of Conan V1, which is now deprecated. :warning:
:warning: At some point in the future, the following documented procedure will be updated on UltiMaker repos. This will then be integrated by LulzBot into the CuraLE forks. I will try to keep this documentation updated as it changes. :warning:

## Developing CuraLE

UltiMaker advises using [PyCharm](https://www.jetbrains.com/products/compare/?product=pycharm&product=pycharm-ce), as they have created preset run configurations that will make getting started easier. There is a free community version available. However, development can also be done in your preferred IDE (I personally use [VSCode](https://code.visualstudio.com/)).

1. First install the build requirements listed [here](https://github.com/lulzbot3d/CuraLE/wiki/Running-CuraLE-from-Source#system-requirements).
   1. You only have to install these build requirements. All dependencies will be handled by Conan.
2. Then [configure Conan](https://github.com/lulzbot3d/CuraLE/wiki/Running-CuraLE-from-Source#1-configure-conan)
   1. This step only needs to be done once, unless you clear your conan cache. You can skip this step for UraniumLE/CuraEngineLE.
3. Then [clone CuraLE](https://github.com/lulzbot3d/CuraLE/wiki/Running-CuraLE-from-Source#2-clone-curale).
   1. If you plan to work with UraniumLE and CuraEngineLE, clone them all in the same root folder. <!--You can find more information about the responsibilities of CuraEngineLE/UraniumLE [here](https://github.com/lulzbot3d/CuraLE/wiki/Project-Overview).-->
4. Now run [conan install](https://github.com/lulzbot3d/CuraLE/wiki/Running-CuraLE-from-Source#3-initialize-the-virtual-python-development-environment)
   1. This will install all dependencies required for Cura including CuraEngineLE and UraniumLE. This will take over 30 minutes on the first run.
   2. UltiMaker advises using the -g PyCharmRunEnv argument here to get the PyCharm run configurations.
If you are using PyCharm you are ready to go, otherwise you must [activate the virtual environment](https://github.com/lulzbot3d/CuraLE/wiki/Running-Cura-from-Source#3-initialize-the-virtual-python-development-environment)
each time you would like to start development and run CuraLE from [the command line](https://github.com/lulzbot3d/CuraLE/wiki/Running-CuraLE-from-Source#5-run-curale).

![Cura starting GIF](Resources/Cura-First-Start.gif)

You can now make changes to your CuraLE project and test them by running CuraLE. If you would like to change the slicing process, follow [these steps](https://github.com/lulzbot3d/CuraLE/wiki/Getting-Started#developing-curaenginele-in-parallel-with-curale) to develop CuraEngineLE.

### Troubleshooting Conan

Here are some tips if you run into issues with conan.

- Make sure you have the [correct conan version](https://github.com/lulzbot3d/CuraLE/wiki/Running-CuraLE-from-Source#system-requirements) installed. You can check this with conan --version.

  - Try to force installing the correct version using `pip install --force-reinstall -v "conan==X.XX.X"` with X.XX.X being the version specified in the [requirements](https://github.com/lulzbot3d/CuraLE/wiki/Running-CuraLE-from-Source#system-requirements).
- Try deleting your [local conan cache](https://docs.conan.io/en/1.53/configuration/download_cache.html). You can do this with `conan remove "*" -f`
  - You must redo the [configure conan](https://github.com/lulzbot3d/CuraLE/wiki/Running-CuraLE-from-Source#1-configure-conan) and [conan install](https://github.com/lulzbot3d/CuraLE/wiki/Running-CuraLE-from-Source#3-initialize-the-virtual-python-development-environment) steps afterwards.
- Do not run conan install using `sudo`. This will mess up the permissions in your cache.
  - If you have installed using sudo, delete your cache.
- Make sure you are not using our internal [conan repository](https://docs.conan.io/en/1.46/uploading_packages/remotes.html).
  - Run this `conan remote remove cura-le`

## Developing UraniumLE in Parallel to CuraLE

> **Note:** Most links in this section are currently dead.

1. First install the build requirements listed [here](https://github.com/lulzbot3d/UraniumLE/wiki/Building-And-Developing#system-requirements).
   1. If you have done this for CuraLE you should have all of the requirements already.
2. Then [clone UraniumLE](https://github.com/lulzbot3d/UraniumLE/wiki/Building-And-Developing#clone-uraniumle).

   Before you can run CuraLE using your development version of UraniumLE, **you must** put UraniumLE into editable mode. Conan stores local copies of all dependencies in `~/.conan`. Editable mode links the UraniumLE dependency in `~/.conan/data/uraniumle/...` to the development copy you've just cloned.

3. Inside your **UraniumLE** folder, add conan as [editable](https://github.com/lulzbot3d/UraniumLE/wiki/Building-And-Developing#developing-uraniumle--in-editable-mode).
   1. What you fill in here does not matter for local development.
      - Example: `conan editable add . uraniumle/5.4.0@jeff/testing`
4. Inside your **CuraLE** folder run [conan install](https://github.com/lulzbot3d/CuraLE/wiki/Running-CuraLE-from-Source#3-initialize-the-virtual-python-development-environment) again with this flag `--require-override=uraniumle/<version>@<username>/<channel>`
   1. Example: `conan install . --build=missing --update -o cura:devtools=True -g VirtualPythonEnv -g PyCharmRunEnv --require-override=uraniumle/5.4.0@jeff/testing`
   2. Store this command somewhere, you will need to use this everytime you run conan install on CuraLE.
5. To test if this worked, delete `UraniumLE/UM/Application.py`. CuraLE should fail to start because this file is missing.

### PyCharm Setup

UltiMaker advises using PyCharm to develop CuraLE and UraniumLE in parallel. It offers excellent support for multi repository projects.

1. With the CuraLE Project open, navigate to File > Open.
2. Click Attach on the popup Dialog
3. Now you should have both CuraLE and UraniumLE open in the same window.

   ![Attaching Uranium GIF](Resources/Cura-Adding-Uranium-Pycharm.gif)

4. Using the built-in git plugin, you can create branches for both projects simultaniously

   ![Creating Branch GIF](Resources/Cura-Creating-Branch-Pycharm.gif)

## Developing CuraEngineLE in Parallel with CuraLE

This section covers developing CuraEngineLE and CuraLE simultaneously.

> **Note** many links in this section are currently dead.

1. First install the build requirements listed [here](https://github.com/lulzbot3d/CuraEngineLE/wiki/Building-CuraEngineLE-From-Source#system-requirements).
2. Then [clone CuraEngineLE](https://github.com/lulzbot3d/CuraEngineLE/wiki/Building-CuraEngineLE-From-Source#2-clone-curaenginele).
3. [Build CuraEngineLE](https://github.com/lulzbot3d/CuraEngineLE/wiki/Building-CuraEngineLE-From-Source#3-install--build-curaenginele-release-or-debug)
   1. Most of the time you want to use Debug mode for the debugger.
4. Run curale with the argument --external-backend or use the external backend run configuration in PyCharm.

   ![Running External Backend GIF](Resources/Cura-Running-External-Backend-Pycharm.gif)

5. Start a slice in CuraLE
6. Run `curaenginele connect 127.0.0.1:49674`

### Troubleshooting Tips

- If you are getting this error `[ERROR] Could not connect to the given address` the port may have changed due to a failed slice.
  - Try incrementing the port number `curaenginele connect 127.0.0.1:49675`.
  - You can find the port in the CuraLE logs `[MainThread] UM.Backend.Backend._onSocketStateChanged [185]: Backend connected on port 49674`
- If you are getting this error `[ERROR] Trying to retrieve setting with no value given: 'setting_name_here'` you are using a branch of CuraLE that is out of sync with CuraEngineLE.
  - Make sure you are on the main branch for both projects or merge main into your working branches on both projects.
