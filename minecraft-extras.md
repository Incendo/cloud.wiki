# cloud-minecraft-extras
The `cloud-minecraft-extras` module contains additional opinionated features for the cloud minecraft platforms, taking advantage of the Kyori [adventure](https://github.com/KyoriPowered/adventure) api for sending text components to minecraft users. On platforms like Sponge and Velocity which include `adventure-api` as the standard text and user interface library, minecraft-extras can be used with no additional dependencies. On platforms that do not natively support `adventure`, like Bukkit and BungeeCord for example, a platform adapter must be used. Learn more about adventure platform adapters at the [adventure docs](https://docs.adventure.kyori.net/platform/index.html).

## The features
### Prebuilt Exception Handlers
Included in minecraft-extras are prebuilt handlers for `ArgumentParseException`, `InvalidCommandSenderException`, `InvalidSyntaxException`, and `NoPermissionException`. These handlers provide improved aesthetics on exception messages, and allow for custom decoration of the messages, for example with a prefix.

Use these exception handlers by creating a new instance of [`MinecraftExceptionHandler`](https://javadoc.commandframework.cloud/cloud/commandframework/minecraft/extras/MinecraftExceptionHandler.html), applying the handlers and decorator you wish to use, and then applying the handlers to the manager. Example:
```java
new MinecraftExceptionHandler<CommandSender>()
    .withArgumentParsingHandler()
    .withInvalidSenderHandler()
    .withInvalidSyntaxHandler()
    .withNoPermissionHandler()
    .withDecorator(message -> myPrefixComponent.append(Component.space()).append(message))
    .apply(commandManager, bukkitAudiences::sender); // bukkitAudiences::sender is simply a method mapping my CommandSender to an Audience
```

### Minecraft-specific help menu generation
minecraft-extras includes a utility for generating attractive help menus for your minecraft projects. These help menus include hover and click elements, pagination of results, and customization of colors and text.

To use the minecraft-extras help menu, first create an instance of [`MinecraftHelp`](https://javadoc.commandframework.cloud/cloud/commandframework/minecraft/extras/MinecraftHelp.html), like so:
```java
new MinecraftHelp<CommandSender>(
        "/myplugin help", // The command which this help menu will be bound to
        bukkitAudiences::sender, // Function mapping your CommandSender type to an adventure Audience
        commandManager
);
```
and to query help and display the results to a user, use the `MinecraftHelp#queryCommands(String, C)` method in the handler for your help command. Continuing with the above example, our help command might look something like this:
```java
manager.command(
    manager.commandBuilder("myplugin")
        .literal("help")
        .argument(StringArgument.<CommandSender>newBuilder("query")
                                .greedy()
                                .asOptional())
        .handler(context -> {
            minecraftHelp.queryCommands(context.getOrDefault("query", ""), context.getSender());
        })
);
```
Something developers may find desirable as well is to use a custom suggestion provider for the query argument, and to suggest syntax strings gotten from a blank query to `CommandHelpHandler#queryHelp` (see [CommandManager#getCommandHelpHandler](https://javadoc.commandframework.cloud/cloud/commandframework/CommandManager.html#getCommandHelpHandler()) and [CommandHelpHandler#queryHelp](https://javadoc.commandframework.cloud/cloud/commandframework/CommandHelpHandler.html#queryHelp(C,java.lang.String)))