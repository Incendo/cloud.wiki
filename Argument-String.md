# String Arguments

## Types

There are three different string argument types:

- single: Takes in a single word (i.e. a string with no spacing)
- greedy: Consumes ALL remaining input
- quoted: Consumes either a word, or a string with spacing surrounded by `"` or `'`


## Create

String arguments can be constructed using:
- `StringArgument.of(name)`: Required single string argument
- `StringArgument.of(name, mode)`: Required string argument of specified type
- `StringArgument.optional(name)`: Optional single string argument
- `StringArgument.optional(name, mode)`: Optional string argument of specified type

Furthermore, a string argument builder can be constructed using `StringArgument.newBuilder(name)`. This allows you to provide a custom suggestion generator, using `StringArgument.Builder#withSuggestionsProvider(BiFunction<CommandContext<C>, List<String>>)`.

## Annotations

The following annotations are supported by default:
- `@Completions`: Give custom (static) completions
- `@Greedy`: Make the string argument greedy