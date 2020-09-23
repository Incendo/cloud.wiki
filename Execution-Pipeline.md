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
- The input is parsed into a command chain and components are written to the context **(2)**.
  - If the command does not fit any existing command descriptions, the sender is notified and the parsing is cancelled.
  - If the command is valid, it will be sent to the postprocessors.
- The command postprocessors get to act on the command and can alter the command context **(3)**. They may now postpone command execution, such is the case with the command confirmation postprocessor.
  - If a postprocessor causes an interrupt, the command will not be executed.
  - If no postprocessor interrupts during the post-processing stage, the command is sent to the executor.
- The command is executed using the command executor.