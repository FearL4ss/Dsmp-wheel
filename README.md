# DonutWheel (Fabric client mod, Minecraft 1.21.11)

Keys: Right Shift = settings, Right Ctrl = HUD on/off (rebind in Controls -> DonutWheel).
Commands: /wheel (settings), /wheel toggle, /wheel test (fake round to preview the UI).

## Getting the .jar
Easiest (no setup): upload this folder to a new GitHub repo -> Actions tab -> "Build mod jar" -> open the run ->
download the artifact "donutwheel-mod". Inside is donutwheel-1.0.0.jar.

Or locally: JDK 21 + Gradle 9.2.1, then run `gradle build` here. Jar = build/libs/donutwheel-1.0.0.jar.

## Installing
Fabric Loader 0.18+ and Fabric API (0.141.1+1.21.11 or newer for 1.21.11) must be in .minecraft/mods next to the jar.

Config files: config/donutwheel.json (settings), config/donutwheel_stats.json (top donor, winners).
