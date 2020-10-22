In general it up to each platform manager to handle command exceptions. Command exceptions are thrown whenever a command cannot be executed normally. This can be for several different reasons, such as:
- The command sender does not have the required permission to use the command ([NoPermissionException](https://javadoc.commandframework.cloud/cloud/commandframework/exceptions/NoPermissionException.html))
- The command sender is of the wrong type ([InvalidCommandSenderException](https://javadoc.commandframework.cloud/cloud/commandframework/exceptions/InvalidCommandSenderException.html))
- The requested command does not exists ([NoSuchCommandException](https://javadoc.commandframework.cloud/cloud/commandframework/exceptions/NoSuchCommandException.html))
- The provided command input is invalid ([InvalidSyntaxException](https://javadoc.commandframework.cloud/cloud/commandframework/exceptions/InvalidSyntaxException.html))
- The input provided to a command argument cannot be parsed ([ArgumentParseException](https://javadoc.commandframework.cloud/cloud/commandframework/exceptions/ArgumentParseException.html#%3Cinit%3E(java.lang.Throwable,java.lang.Object,java.util.List)))

In general, the command managers are highly encouraged make use of [CommandManager#handleException](https://javadoc.commandframework.cloud/cloud/commandframework/CommandManager.html#handleException(C,java.lang.Class,E,java.util.function.BiConsumer)), in which case you may override the exception handling using [CommandManager#registerExceptionHandler](https://javadoc.commandframework.cloud/cloud/commandframework/CommandManager.html#registerExceptionHandler(java.lang.Class,java.util.function.BiConsumer)). 

ArgumentParseException is a special case, which makes use of the internal caption system. (Nearly) all argument parsers in cloud will throw [ParserException](https://javadoc.commandframework.cloud/cloud/commandframework/exceptions/parsing/ParserException.html) on invalid input, in which case you are able to override the exception message by configuring the manager's [CaptionRegistry](https://javadoc.commandframework.cloud/cloud/commandframework/captions/CaptionRegistry.html). By default, cloud uses a [FactoryDelegatingCaptionRegistry](https://javadoc.commandframework.cloud/cloud/commandframework/captions/FactoryDelegatingCaptionRegistry.html), which allows you to override the exception handling per caption key. All standard caption keys can be found in [StandardCaptionKeys](https://javadoc.commandframework.cloud/cloud/commandframework/captions/StandardCaptionKeys.html). Many of the platform implementations have their own caption key classes.

The caption keys have JavaDoc that list their replacement variables. The message registered for the caption will have those variables replaced with values specific to the parsing instance. `{input}` is accepted by all parser captions, and will be replaced with the argument input that caused the exception to be thrown.

### Example

If one wanted to translated the exception message for the boolean parser into a different language, say Swedish, one could do something like:

```java
final CaptionRegistry<YourSenderType> registry = manager.getCaptionRegistry();
if (registry instanceof FactoryDelegatingCaptionRegistry) {
  final FactoryDelegatingCaptionRegistry<YourSenderType> factoryRegistry = (FactoryDelegatingCaptionRegistry<YourSenderType>) registry;
  factoryRegistry.registerMessageFactory(
    StandardCaptionKeys.ARGUMENT_PARSE_FAILURE_BOOLEAN,
    (context, key) -> "'{input}' är inte ett tillåtet booelskt värde"
  );
}
```
