# Adding New Printers

> **Note: This section is primarily included as reference to future LulzBot devs regarding adding any future new LulzBot Printers

## Getting started

This guide can be followed to create machine profiles for an unsupported printer.

For a printer, you need at least 2 types of files which we call definition files:

- **A machine definition file** which defines the attributes of your machine. <!--You can use [this](https://github.com/lulzbot3d/CuraLE_Resources/blob/main/definitions/lulzbot.def.json) as a template.--> For more details, you can check the [Machine Definition Files page](Definition-Files-Explained).
- **A number of extruder definition files** which defines the attributes of the extruders on your machine.
  - If your machine only has 1 extruder, then you only need 1 extruder definition file. See [Machine Definition Files page](Definition-Files-Explained) for more details.

For your machine, let's say "My LulzBot", you can follow the steps below:

> **Please Note:** For the following section, with regards to CuraLE, our definition files are stored in a seperate repository. The directories listed below can be found in [CuraLE_Resources](https://github.com/lulzbot3d/CuraLE_Resources).

- Create a machine definition file and give it a unique machine ID, e.g. `my_lulzbot.def.json`
- Create extruder definition file(s) and give them unique names, such as `my_lulzbot_extruder_0.def.json`, `my_lulzbot_extruder_1.def.json`, etc. It depends on how many extruders your machine has.
- Open `my_lulzbot.def.json` and edit it to fit your machine's attributes.
- Do the same for your extruder definition files, so the files contain the correct information about your machine.
- For the machine definition file, you need to put it in the `definitions` directory
- For the extruder definition files, you need to put them in the `extruders` directory
- If you have a 3D model of your bed platform you can put it in the `meshes` directory and put the name of the file under "platform" in `my_lulzbot.def.json`
- Set your machine's dimensions with `machine_width`, `machine_depth`, and `machine_height`. For multi-extrusion printers, this volume needs to be the union of all positions that any nozzle can reach! Big offsets between different nozzles may cause the build volume to need to become larger, if the gantry is the limiting factor of your printer's size.
- If your printer's origin is in the center of the bed, set `machine_center_is_zero` to true.
- Set your print head dimensions with the `machine_head_shape` parameters.
- Set the start and end gcode in `machine_start_gcode` and `machine_end_gcode`.

Once you are done, put the profile you have made into `definitions`, or into the user settings `definitions` folder. For extruder definition files, you need to put them in `extruders`, or into the user settings `extruders` folder.
<!--
## Dual- or multi-extrusion

If you want to make a definition for a multi-extrusion printer, have a look at [this](https://github.com/Ultimaker/Cura/blob/main/resources/definitions/ultimaker_original_dual.def.json) as a template, along with the two extruder definitions it references [here](https://github.com/Ultimaker/Cura/blob/master/resources/extruders/ultimaker_original_dual_1st.def.json) and [here](https://github.com/Ultimaker/Cura/blob/master/resources/extruders/ultimaker_original_dual_2nd.def.json)

## Examples

  * Other printer definitions can be found [here](https://github.com/Ultimaker/Cura/tree/main/resources/definitions)
  * Different extruders can be found [here](https://github.com/Ultimaker/Cura/tree/main/resources/extruders)
  * Material and Quality profiles (for the UM3) can be found [here](https://github.com/Ultimaker/Cura/tree/main/resources/quality/ultimaker3)
  * Examples of custom nozzle profiles can be found [here](https://github.com/Ultimaker/Cura/tree/main/resources/variants)
-->
## Publishing

### Checklist Before Creating Pull Request

- Make sure your extruder and printer definitions are not overwriting the default values in fdmextruder.def.json and fdmprinter.def.json with the same default value that is defined in these files. These values only bulk up the definition files without doing anything.
- Don't delete quality profiles without creating an upgrader script.

To publish your new machine definition and qualities, please submit a pull request on the `main-dev` branch of the [CuraLE_Resources](https://github.com/lulzbot3d/CuraLE_Resources) repository.
