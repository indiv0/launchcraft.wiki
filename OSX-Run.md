Install
=======

Ensure you have installed the Minecraft launcher.

Either download the latest Launchcraft executable in the [Releases](https://github.com/Indiv0/launchcraft/releases) section, or [compile](https://github.com/Indiv0/launchcraft/wiki/OSX-compile) it on your own.

Run the packaged/supplied Launchcraft executable by double-clicking it.

If you choose to install Forge, the script will download the jar for you into the script's directory, then quit.
You must run `forge.jar`, select `Install Client`, then run the script again.
Now that Forge is installed, when it asks you to `(re)install` press `N`.

Play
====

Launch minecraft.

Select your minecraft profile, enter `Edit Profile`.

Change `Use Version:` to `release indiv0`.

If you choose to use Forge/FML you **MUST** add the following to `JVM Arguments` in your profile:

    -Dfml.ignoreInvalidMinecraftCertificates=true -Dfml.ignorePatchDiscrepancies=true

Save the profile.

Enjoy the game!

Forge
=====

Uninstalling Forge mods must be done *manually* by deleting the unneeded mods from `.minecraft/mods/`.

REI's Minimap
=============

The latest version of REI's Minimap is **not compatible** with Forge.

Shader Mod
==========

If you install SEUS Shaders, you must also use get a shaderpack like [SEUS v10.0 Standard](http://download687.mediafire.com/yoqg3739pj6g/je8gjk8atytbmh5/SEUS+v10.0+Standard.zip) from [here](http://www.minecraftforum.net/topic/1544257-164shaders-mod-v221-updated-by-karyonix/) and place it in `.minecraft/shaderpacks/`, without extracting the `.zip`. Create the `shaderpacks` folder if it doesn't exist.

Then, when you run Minecraft, you must go into `Options`, `Shaders`, and select your desired shaderpack.


