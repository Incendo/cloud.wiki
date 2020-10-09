## Introduction

In order to use cloud, you need a command manager ([source](https://github.com/Sauilitired/cloud/blob/master/cloud-core/src/main/java/cloud/commandframework/CommandManager.java)).
We have pre-made implementations for some popular Discord & Minecraft platforms, but cloud can be used in any application that has
some sort of text input. 

To see how to create a command manager for Minecraft, see [this](./Minecraft) page. To see how to create a command manager for Discord, see [this](./Discord) page. This wiki page will discuss concepts that apply to all platforms, and should be read regardless of which platform you are creating commands for.

## Creating a manager

All command manager implementations need an execution coordinator ([source](https://github.com/Sauilitired/cloud/blob/master/cloud-core/src/main/java/cloud/commandframework/execution/CommandExecutionCoordinator.java)). This is a utility responsible for coordinating the execution and parsing of commands. In most cases you will probably want to execute the command on the calling thread. In that case, you should use `CommandExecutionCoordinator.simpleCoordinator()` to create your coordinator instance. If you instead want to execute your commands asynchronously, you should use `AsynchronousCommandExecutionCoordinator` ([source](https://github.com/Sauilitired/cloud/blob/master/cloud-core/src/main/java/cloud/commandframework/execution/AsynchronousCommandExecutionCoordinator.java)).

If you are not using one of the pre-made platforms, you also need to supply a command registration handler ([source](https://github.com/Sauilitired/cloud/blob/master/cloud-core/src/main/java/cloud/commandframework/internal/CommandRegistrationHandler.java)). This is an interface responsible for binding the commands to your platform. If your platform has no native command concept, you can use `CommandRegistrationHandler.nullCommandRegistrationHandler()` to create a no-op registration handler.

The manager has settings that can be set using `Commandmanager#setSetting` that will allow you to change the behaviour of the manager. You can also provide exception handlers, suggestion processors ([source](https://github.com/Sauilitired/cloud/blob/master/cloud-core/src/main/java/cloud/commandframework/execution/CommandSuggestionProcessor.java)), syntax formatters ([source](https://github.com/Sauilitired/cloud/blob/master/cloud-core/src/main/java/cloud/commandframework/arguments/CommandSyntaxFormatter.java)), pre- and postprocessors (see [Execution Pipeline](./Execution-Pipeline))