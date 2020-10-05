<p align="center">
  <img src="https://i.imgur.com/yLfXYLH.png" (>
</p>

Commands consist out of chains of "arguments" that are parsed from user input. These arguments can either be static (literals) or variable. Variable arguments are parsed into different types using argument parsers. Variable arguments may either be required (in which case they must be provided by the sender) or they can be optional, where they may have a default value.

An example command is `cp <source> <destination> [flags...]`. This command consists of four arguments:
1. The literal "cp"
2. A required variable argument "source"
3. A required variable argument "destination"
4. Optional command flags.

The command flags are treated differently from normal command arguments and are discussed in the "Flags" page.

If the user types in `cp ./this ./that --recursive`, a command context is then built from this input, mapping "source" to "./this", "dest" to "./that" and notes that the "resursive" flag is present. 

Any argument along the command chain may have a command handler attached to it, but every unique path along the tree will only have one non-ambiguous command handler attached to it. This guarantees that the command parsing is always deterministic.

A more detailed explanation of the command parsing can be found in [AS_2020_Commands.pdf](https://github.com/Sauilitired/Sauilitired/blob/master/AS_2020_09_Commands.pdf).