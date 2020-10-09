# Floating Point Arguments

## Types

There are two different floating point argument types:

- float
- double


## Create

All floating point types are created the same way, the only difference is the class. These examples will use `FloatArgument`, but the same
methods are available in `DoubleArgument`.

Floating point arguments can be constructed using:
- `FloatArgument.of(name)`: Required float argument without a range
- `FloatArgument.optional(name)`: Optional float argument without a range
- `FloatArgument.optional(name, default)`: Optional float argument without a range, with a default value

Furthermore, an floating point argument builder can be constructed using `FloatArgument.newBuilder(name)`. This allows you to provide a custom suggestion generator, using `FloatArgument.Builder#withSuggestionsProvider(BiFunction<CommandContext<C>, List<String>>)`, and set minimum and maximum values.

## Annotations

The following annotations are supported by default:
- `@Range`: Specify an allowed range