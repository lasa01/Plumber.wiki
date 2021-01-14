# Frequently Asked Questions

## General Issues

### Why doesn't the addon show up when installed?

You probably downloaded `io_import_vmf-master.zip` which is the source code.
That's the wrong file.
You need to download a file called `io_import_vmf.zip` from the [releases page](https://github.com/lasa01/io_import_vmf/releases).

### Why can't I click on `Transform VMF 3D Sky` after selecting the 3D sky?

The empty object called `sky_camera_{some numbers}` needs to be selected as the active object for it to work.
It's automatically selected after the map is imported,
but you can manually reselect it if you accidentally deselected it.


## Console Errors

### `[ERROR] OPTIMIZING PROP prop_static_xxxxx FAILED: 'bpy_prop_collection[key]: key "Armature" not found'`
This can happen if your Blender is in German or some other non-English language.
You can either disable `Optimize props` in the import settings or change the language to English to work around the problem.

## General Questions

### Can I export the map as VMF?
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
