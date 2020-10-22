### Explanation

Command proxying is a feature that allows you to forward a command chain to another command chain. More specifically, a "proxy" of a command is a command which has all of the same *required* arguments in the *same* order as the original command. Essentially, they can be thought of as more powerful command aliases.

It is easier understood by an example. Imagine you have a warp command in a game, let's call it `/game warp me <warp>` but you feel like it's a little too verbose for common use, you may then choose to introduce a `/warpme <warp>` command proxy that gets forwarded to the original command.

### Use

#### Builder

To create a command proxy, you can use [Command.Builder#proxies(Command)](https://javadoc.commandframework.cloud/cloud/commandframework/Command.Builder.html#proxies(cloud.commandframework.Command)). Please note the documentation of the method, which reads:

> Make the current command be a proxy of the supplied command. This means that all of the proxied commands variable command arguments will be inserted into this builder instance, in the order they are declared in the proxied command. Furthermore, the proxied commands command handler will be showed by the command that is currently being built. If the current command builder does not have a permission node set, this too will be copied.

#### Annotation

There is also an annotation version of the builder method, namely [@ProxiedBy](https://javadoc.commandframework.cloud/cloud/commandframework/annotations/ProxiedBy.html). It can be added on top of a `@CommandMethod` to automatically generate a proxying command.

To implement the warp example using `@ProxiedBy` one could do:

```java
@ProxiedBy("warpme")
@CommandMethod("game warp me <warp>")
public void warpMe(final @NonNull GamePlayer player, final @NonNull @Argument("warp") Warp warp) {
    player.teleport(warp);
}
```
