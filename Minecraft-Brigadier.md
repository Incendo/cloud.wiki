[Brigadier](https://github.com/Mojang/Brigadier) is Mojang's command parser and dispatcher for Minecraft: Java Edition. It was released in version 1.13, and is available in notchian servers and clients released since. The most notable feature of Brigadier is the real-time argument parsing and feedback system, which allows you to see whether or not your argument is valid while writing it. This feature works the primitive Java types, and some serializable types in the Minecraft: Java Edition client.

Cloud has Brigadier hooks for: Velocity 1.10+, Paper 1.15+ (1.13+ using [commodore](https://github.com/lucko/commodore)), Spigot 1.13 using [commodore](https://github.com/lucko/commodore) and Sponge v8+. When using Paper and Spigot, it is opt-in (see the platform specific documentation for more information). 

Cloud will try to hook into the Mojang (net.minecraft.server) serializable types. In most cases this works when using the platform specific argument types, such as Location. You can also create your own mappings. See the platform adapter JavaDoc for more information.

## Screenshots

Here are some screenshots showing different Brigadier features:

![Serializable Types](https://i.imgur.com/sGWQmSi.png)
![Colours](https://i.imgur.com/OZri4qV.png)
![Syntax Hinting](https://i.imgur.com/fGOMJEx.png)