# Frequently Asked Questions

- [General Issues](#general-issues)
  * [How to install the addon?](#how-to-install-the-addon)
  * [Why doesn't the addon show up when installed?](#why-doesnt-the-addon-show-up-when-installed)
  * [Why can't I click on `Transform VMF 3D Sky` after selecting the 3D sky?](#why-cant-i-click-on-transform-vmf-3d-sky-after-selecting-the-3d-sky)
  * [Why are all the props in the center after importing?](#why-are-all-the-props-in-the-center-after-importing)
  * [Why am I getting weird errors after updating the addon?](#why-am-i-getting-weird-errors-after-updating-the-addon)
  * [Why does the addon say that SourceIO isn't installed even though it is?](#why-does-the-addon-say-that-sourceio-isnt-installed-even-though-it-is)
- [Console Errors](#console-errors)
  * [`[WARNING] UNSUPPORTED MATERIAL PARAMS: whatever`](#warning-unsupported-material-params-whatever)
  * [`[ERROR] LOADING OVERLAY FAILED: NO OVERLAY TARGET FACES FOUND FOR info_overlay_xxxxx`](#error-loading-overlay-failed-no-overlay-target-faces-found-for-info_overlay_xxxxx)
  * [`[ERROR] MODEL/MATERIAL x NOT FOUND`](#error-modelmaterial-x-not-found)
  * [`AttributeError: 'Scene' object has no attribute 'vs'`](#attributeerror-scene-object-has-no-attribute-vs)
  * [`[ERROR] OPTIMIZING PROP prop_static_xxxxx FAILED: 'bpy_prop_collection[key]: key "Armature" not found'`](#error-optimizing-prop-prop_static_xxxxx-failed-bpy_prop_collectionkey-key-armature-not-found)
  * [`ModuleNotFoundError: No module named 'vmfpy'`](#modulenotfounderror-no-module-named-vmfpy)
  * [`Exception: Incompatible SourceIO version. Only versions up to 3.7.0 are supported.`](#exception-incompatible-sourceio-version-only-versions-up-to-370-are-supported)
- [General Questions](#general-questions)
  * [Can I export the map as VMF?](#can-i-export-the-map-as-vmf)
  * [Does this work for Apex Legends?](#does-this-work-for-apex-legends)
  * [How to export the map into other 3D software?](#how-to-export-the-map-into-other-3d-software)
  * [(Experimental) How to export into Unreal Engine 4?](#experimental-how-to-export-into-unreal-engine-4)
  * [How to import the players and camera too?](#how-to-import-the-players-and-camera-too)

If you run into issues, please first check if your issue is listed here and if the instructions help fix it.
Always make sure you are using the latest version of the addon and a supported Blender version (2.82 or newer).
If you encounter an issue not covered here or the instructions didn't solve your issue,
you can ask on the [AGR TechSupport Discord's](https://discord.gg/wd8Rcdj) #blender channel
or open a new issue on the [issues page](https://github.com/lasa01/io_import_vmf/issues).

## General Issues

### How to install the addon?
Read the README, more specifically the [Installation section](https://github.com/lasa01/io_import_vmf#installation).

### Why doesn't the addon show up when installed?
You probably downloaded `io_import_vmf-master.zip` which is the source code.
That's the wrong file.
You need to download a file called `io_import_vmf.zip` from the [releases page](https://github.com/lasa01/io_import_vmf/releases).

### Why can't I click on `Transform VMF 3D Sky` after selecting the 3D sky?
The empty object called `sky_camera_{some numbers}` needs to be selected as the active object for it to work.
It's automatically selected after the map is imported,
but you can manually reselect it if you accidentally deselected it.

### Why are all the props in the center after importing?
Some kind of error happened during the import.
Open the Blender console from `Window -> Toggle System Console` and see if there are any errors.

### Why am I getting weird errors after updating the addon?
Blender *should* overwrite the old files, but seems that isn't always the case.
You should try removing the addon and reinstalling.

### Why does the addon say that SourceIO isn't installed even though it is?
The SourceIO directory is most likely named wrong.
Go to `%appdata%\Blender Foundation\Blender\{blender version}\scripts\addons` and rename the SourceIO-master folder to SourceIO to fix it.

## Console Errors

### `[WARNING] UNSUPPORTED MATERIAL PARAMS: whatever`
Just ignore it. Be warned that your materials aren't fully accurate though.

### `[ERROR] LOADING OVERLAY FAILED: NO OVERLAY TARGET FACES FOUND FOR info_overlay_xxxxx`
BSPSource usually creates some overlays that aren't anywhere. Just ignore it, maybe it will be fixed someday.

### `[ERROR] MODEL/MATERIAL x NOT FOUND`
If only some models/textures are missing,
you most likely forgot to check `Extract embedded files` when decompiling the map.
If `Smart extracting` was enabled in BSPSource, try to disable it.
If your BSPSource doesn't have these settings, make sure it is updated.

Also make sure that the decompiled map (.vmf file) and the folder containing the extracted files have the same name.
If your BSPSource was outdated when you decompiled the map, the .vmf file could have a `_d` suffix the folder doesn't have.

If most or all models and textures are missing, you either selected the wrong game when importing, or your game is not configured properly.
Make sure the correct game is selected.
See [the configuration section in the README](https://github.com/lasa01/io_import_vmf#configuration)
for instructions on how to correctly configure the addon.

### `AttributeError: 'Scene' object has no attribute 'vs'`
You forgot to enable Blender Source Tools after installing it. Go to the preferences and enable BST to fix it.

### `[ERROR] OPTIMIZING PROP prop_static_xxxxx FAILED: 'bpy_prop_collection[key]: key "Armature" not found'`
This can happen if your Blender is in German or some other non-English language.
You can either disable `Optimize props` in the import settings or change the language to English to work around the problem.

### `ModuleNotFoundError: No module named 'vmfpy'`
This is a weird issue. Try to remove the addon and reinstall. I guess you can also try to restart your PC.

### `Exception: Incompatible SourceIO version. Only versions up to 3.7.0 are supported.`
The error tells you what's wrong. You shouldn't be using SourceIO anyway, BST works better.
I won't add support for newer versions since the integration would get really messy.

## General Questions

### Can I export the map as VMF?
No.

### Does this work for Apex Legends?
No.

### How to export the map into other 3D software?
These general steps should work for almost any software.
However, you can't export advanced materials (such as blended walls etc.) with this method.
The exported simple materials could be different from in-game materials.

1. Import the VMF with the `Simple materials` setting enabled.
2. Save the blender project.
3. Press `File -> External Data -> Unpack -> Unpack All Into Files`.
4. (Not always required but could fix some problems) Select All with `A`. Press `Objects > Relations > Make Single User > Object & Data`.
5. Go to `File -> Export` and export as either FBX or OBJ.

FBX exports normal maps but no opacity masks.
OBJ doesn't export normal maps but exports opacity masks.

### (Experimental) How to export into Unreal Engine 4?
This is an experimental method for advanced users, you should use the general method above unless you want to experiment.

You can use [Blender Datasmith Export](https://github.com/0xafbf/blender-datasmith-export/) to export Blender scenes into UE4.
The addon converts material nodes into UE4-equivalent nodes, so it should work without `Simple Materials` enabled.

The `Map Range` node is however not supported (which is required for blended materials).
I have forked the addon and added support for that node [here](https://github.com/lasa01/blender-datasmith-export/tree/map-range).
There are still two issues: the addon requires paid (40$) DatasmithBlenderContent for full material support,
and the prop color implementation can't be translated into UE4, so you will probably need to remove it from every prop material (the Object Data node).

### How to import the players and camera too?
You can do this with HLAE AGR.
See the [advancedfx home page](https://www.advancedfx.org/)
and [mirv_agr section](https://github.com/advancedfx/advancedfx/wiki/Source%3Amirv_agr) on the advancedfx wiki.
You can use the enhanced AGR importer this addon provides to import AGR files with advanced materials,
without manually decompiling or downloading models.

You need to however rotate the imported map by 90 or -90 degrees in the Z axis to line it up with the AGR.
One easy way of doing this is the following:

1. Import the map before doing anything else.
3. Create a new empty object using `Shift + A`. Move the object to the center (position 0 0 0).
2. Select all using `A`.
3. `Ctrl + P` -> `Object (Keep Transform)`.
4. Rotate the empty object to rotate the whole map. Set Z rotation to -90 or 90 (whichever works).

You can hide the empty object to also hide the annoying lines.