# CirKit documentation

## User's perspective (in preperation)

### First steps

CirKit is a command-line interface. After calling `build/programs/cirkit` a shell prompt is printed to the screen. In order to see all available commands type `help`. This prints a list with all commands a short description for each of them. To see more details about a command and its usage type `<command> -h`, e.g., `read_aiger -h`.

CirKit can be called in three different modes:

1. **Interactive mode:** This is the default mode as described above
2. **Bash mode:** `-c` In this mode, commands are provided to CirKit from outside, e.g.,

        build/programs/cirkit -c "read_aiger file.aig; cone -o y; simulate -at; quit"

  The flag `-e` additionally prints each command to the screen, e.g.,

      build/programs/cirkit -ec "read_aiger file.aig; cone -o y; simulate -at; quit"

3. **Batch mode:** `-f` In this mode, commands are read line-by-line from a file, e.g.,

        build/programs/cirkit -f command_file

  Again, the flag `-e` additionally prints each command to the scree before execution.

### Store concept
### Logging
### Interfacing with ABC