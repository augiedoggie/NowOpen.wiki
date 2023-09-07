# Creating A Predefined Launcher

This is primarily intended for launchers that you wish to have included in this repository via a pull request.

1. Make a copy of the [LauncherTemplate.rdef](../src/branch/main/Source/LauncherTemplate.rdef) file in the [Source](../Haiku/NowOpen/src/branch/main/Source) directory and rename it to the name of your launcher.

2. Edit the rdef file and adjust the `app_signature`, `file_types`, `vector_icon`, and `LaunchCommand` resources.

3. You must then add it to the [Jamfile](../Haiku/NowOpen/src/branch/main/Jamfile) with a command like `BuildLauncher MyApp ;`
