# cloud-discord

This directory hosts [Discord Bot API](https://discord.com) specific implementations of cloud.

## cloud-javacord
[Javacord](https://github.com/Javacord/Javacord) mappings for cloud. You can read more about examples and details about the usage [here](./Discord-Javacord)

### dependency
**maven**:
```xml
<dependency>
    <groupId>cloud.commandframework</groupId>
    <artifactId>cloud-javacord</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

**gradle**:
```groovy
dependencies {
    implementation 'cloud.commandframework:cloud-javacord:1.0.0-SNAPSHOT'
}
```

### setup
Simply do:
```java
final JavacordCommandManager<YourSender> javacordCommandManager = new JavacordCommandManager<>(
  discordApi, yourExecutionCoordinator, forwardMapper, backwardsMapper, prefixMapper, permissionMapper);
```
The `forwardMapper` is a function that maps your chosen sender type to our custom [JavacordCommandSender](https://javadoc.commandframework.cloud/cloud/commandframework/javacord/sender/JavacordCommandSender.html), and the `backwardsMapper`does the opposite. In the case that you don't need a custom sender type, you can simply use `JavacordCommandSender` as the generic type and pass `Function.identity()` as the forward and backward mappers.
