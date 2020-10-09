# Integer Arguments

## Types

There are four different integer argument types:

- byte
- short
- int
- long


## Create

All integer types are created the same way, the only difference is the class. These examples will use `IntegerArgument`, but the same
methods are available in `ByteArgument`, `ShortArgument`, and `LongArgument`.

Integer arguments can be constructed using:
- `IntegerArgument.of(name)`: Required integer argument without a range
- `IntegerArgument.optional(name)`: Optional integer argument without a range
- `IntegerArgument.optional(name, default)`: Optional integer argument without a range, with a default value

Furthermore, an integer argument builder can be constructed using `IntegerArgument.newBuilder(name)`. This allows you to provide a custom suggestion generator, using `IntegerArgument.Builder#withSuggestionsProvider(BiFunction<CommandContext<C>, List<String>>)`, and set minimum and maximum values.

## Annotations

The following annotations are supported by default:
- `@Range`: Specify an allowed range