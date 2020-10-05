# The command execution pipeline

<p align="center">
  <img align="center" src="https://imgur.com/2wcEuYL.png" />
</p>

When a command is entered by a player, it goes through the following stages:

- It is turned into string tokens. This is used to create the input queue.
- A command context is created for the input queue, and the command sender.
- The command is passed to the preprocessors, which may alter the input queue or write to the context **(1)**. 
  - If a preprocessor causes an interrupt using `ConsumerService.interrupt()` then the context will be filtered out and the command will not be parsed.
  - If no preprocessor filters out the context, the context and input is ready to be parsed into an executable command.
- The input is parsed into a command chain and components are written to the context.
  - If the command does not fit any existing command descriptions, the sender is notified and the parsing is cancelled.
  - If the command is valid, it will be sent to the postprocessors.
- The command postprocessors get to act on the command and can alter the command context **(2)**. They may now postpone command execution, such is the case with the command confirmation postprocessor.
  - If a postprocessor causes an interrupt, the command will not be executed.
  - If no postprocessor interrupts during the post-processing stage, the command is sent to the executor.
- The command is executed using the command executor.


## (1) Preprocessing

Command preprocessing happens before the input has been pasted to the command tree for parsing. To register a preprocessor, implement `cloud.commandframework.execution.preprocessor.CommandPreProcessor`:

```java
public class YourPreProcessor<C> implements CommandPreprocessor<C> {

    @Override
    public void accept(final CommandPreprocessingContext<C> context) {
        /* Act on the context */
        if (yourCondition) {
            /* Filter out the context so that it is never passed to the parser */
            ConsumerService.interrupt();
        }
    }

}
```

Then register the preprocessor using `CommandManager#registerCommandPreProcessor(CommandPreprocessor<C>)`.

## (2) Postprocessing

Command postprocessing happen after the input has been parsed into a command chain, but before the command is executed. To register a postprocessor, implement `cloud.commandframework.execution.postprocessor.CommandPostProcessor`:

```java
public class YourPostprocessor<C> implements CommandPostprocessor<C> {

    @Override
    public void accept(final CommandPostprocessingContext<C> context) {
        /* Act on the context */
        if (yourCondition) {
            /* Filter out the context so that it is never passed to the executor */
            ConsumerService.interrupt();
        }
    }

}
```

Then register the postprocessor using `CommandManager#registerCommandPostProcessor(CommandPostprocessor<C>)`.