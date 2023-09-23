# Frequently Asked Questions

- [General Issues](#general-issues)
  * [How to install the addon?](#how-to-install-the-addon)
  * [Why doesn't the addon show up when installed?](#why-doesnt-the-addon-show-up-when-installed)
  * [Why can't I click on `Transform VMF 3D Sky` after selecting the 3D sky?](#why-cant-i-click-on-transform-vmf-3d-sky-after-selecting-the-3d-sky)

- [Console Errors](#console-errors)
  * [`[Plumber] [ERROR] overlay xxxxx: no geometry was imported for the sides the overlay was applied to`](#plumber-error-overlay-xxxxx-no-geometry-was-imported-for-the-sides-the-overlay-was-applied-to)
  * [`[Plumber] [ERROR] overlay xxxxx: overlay contains invalid uv data`](#plumber-error-overlay-xxxxx-overlay-contains-invalid-uv-data)
  * [`[Plumber] [ERROR] model/prop/material ...: io error reading x: no such file`](#plumber-error-modelpropmaterial--io-error-reading-x-no-such-file)
- [General Questions](#general-questions)
  * [Can I export the map as VMF?](#can-i-export-the-map-as-vmf)
  * [Does this work for CS2 or Apex Legends?](#does-this-work-for-cs2-or-apex-legends)
  * [How to export the map into other 3D software?](#how-to-export-the-map-into-other-3d-software)
  * [How to export into Unreal Engine 4 with blended materials?](#how-to-export-into-unreal-engine-4-with-blended-materials)
  * [How to import the players and camera too?](#how-to-import-the-players-and-camera-too)

If you run into issues, please first check if your issue is listed here and if the instructions help fix it.
Always make sure you are using the latest version of the addon and a supported Blender version (2.90 or newer).
If you encounter an issue not covered here or the instructions didn't solve your issue,
you can ask on the [AGR TechSupport Discord's](https://discord.gg/wd8Rcdj) #blender channel
or open a new issue on the [issues page](https://github.com/lasa01/io_import_vmf/issues).

## General Issues

### How to install the addon?
Read the README, more specifically the [Installation section](https://github.com/lasa01/io_import_vmf/tree/plumber-1.0#installation).

### Why doesn't the addon show up when installed?
You probably downloaded `io_import_vmf-master.zip` which is the source code.
That's the wrong file.
You need to download a file called something like `plumber-v1.0.0-Windows.zip` from the [releases page](https://github.com/lasa01/io_import_vmf/releases).

### Why can't I click on `Transform VMF 3D Sky` after selecting the 3D sky?
The empty object called `sky_camera_{some numbers}` needs to be selected as the active object for it to work.
It's automatically selected after the map is imported,
but you can manually reselect it if you accidentally deselected it.

## Console Errors

### `[Plumber] [ERROR] overlay xxxxx: no geometry was imported for the sides the overlay was applied to`
BSPSource usually creates some overlays that aren't anywhere. Just ignore it, maybe it will be fixed someday.

### `[Plumber] [ERROR] overlay xxxxx: overlay contains invalid uv data`
BSPSource usually creates some broken overlays. Just ignore it.

### `[Plumber] [ERROR] model/prop/material ...: io error reading x: no such file`
If only some models/textures are missing,
you most likely forgot to check `Extract embedded files` when decompiling the map.
If `Smart extracting` was enabled in BSPSource, try to disable it.
If your BSPSource doesn't have these settings, make sure it is updated.

Also make sure that the decompiled map (.vmf file) and the folder containing the extracted files have the same name.
If your BSPSource was outdated when you decompiled the map, the .vmf file could have a `_d` suffix the folder doesn't have.

If most or all models and textures are missing, you most likely selected the wrong game when importing.
Make sure the correct game is selected.

## General Questions

### Can I export the map as VMF?
No. I'm not currently aware of any other reliable solutions for this either.

### Does this work for CS2 or Apex Legends?
No. For CS2 map importing see SourceIO.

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

### How to export into Unreal Engine 4 with blended materials?
You can use Blender Datasmith Export to export Blender scenes into UE4.
The addon converts material nodes into UE4-equivalent nodes, so it will work without `Simple Materials` enabled.

The `Map Range` node is however not supported (which is required for blended materials).
I have forked the addon and added support for that node [here](https://github.com/lasa01/blender-datasmith-export).
You need to install the fork linked above before continuing (the master branch, which the link leads to). 

The addon requires paid (40$) DatasmithBlenderContent for full material support.

You also need to run [this script](https://gist.github.com/lasa01/efacca7853d68a7ebd9f03979e5d6b8b) in Blender before exporting.
It will make the imported materials datasmith-compatible, but will remove prop colors since they can't be ported.

### How to import the players and camera too?
You can do this with HLAE AGR.
See the [advancedfx home page](https://www.advancedfx.org/)
and [mirv_agr section](https://github.com/advancedfx/advancedfx/wiki/Source%3Amirv_agr) on the advancedfx wiki.

You need to however rotate the imported map by 90 or -90 degrees in the Z axis to line it up with the AGR.
One easy way of doing this is the following:

1. Import the map before doing anything else.
3. Create a new empty object using `Shift + A`. Move the object to the center (position 0 0 0).
2. Select all using `A`.
3. `Ctrl + P` -> `Object (Keep Transform)`.
4. Rotate the empty object to rotate the whole map. Set Z rotation to -90 or 90 (whichever works).

You can hide the empty object to also hide the annoying lines.