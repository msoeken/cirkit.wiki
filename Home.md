# CirKit documentation

## First steps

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

## Store concept

Shared data such as circuits or truth tables that can be read and write from commands are stored in _stores_. Each data structure has its own store and each store can hold more than one element. Call `store -h` to see all available stores. Each store has its own command flag for access, e.g., `-a` for AIGs and `-t` for truth tables. Also, each store has a pointer to the current store element and most of the commands use the current element as the default one. The current element can be changed with `current`, e.g., `current -a 1` to set the current index for AIGs to 1.

It follows a longer example:

    read_aiger file1.aig
    read_aiger file2.aig
    store --show -a
    read_aiger -n file3.aig
    store --show -a
    current -a 0
    store --clear -a

First `file1.aig` is read into the store. The second command reads `file2.aig` and overrides the current entry. This can be shown with `store --show -a`. One element is in the store. When passing `-n` to `read_aiger` as in the fourth command a new entry is added to the store and the current index is updated to the new entry. With `current -a 0` the current index is reset to 0 and `store --clear -a` clears the store from all AIGs.

Most of the commands work on one data structure, then it's not necessary to specify the store. Some commands work on more data structures which requires to specify which store to choose. Finally, there are some generic commands that work on all data structures. These are `store`, `ps`, `show`, `print`, `ps`, and `current`. The command `ps` prints brief statistics about the current store entry to the terminal, `show` visualizes the current store entry, and `print` prints a textual representation of the store entry to the terminal.

## Logging

Passing `-l file.log` to `cirkit` creates a log file of the session. This option is particularly useful in batch mode. The log file contains a JSON array with an entry for each command. Each entry contains at least the full command that was run and the time at which the command was started to execute. Some commands write additional data into the log file. For example, `ps -a` writes number of inputs, outputs, and AND gates of an AIG, and `quit` writes several information about the computer on which CirKit is run. Being a JSON array, the log file can be easily parsed as many programming languages have a JSON library.

Some helper functions to parse the log file and, e.g., create ASCII tables from them can be found in `utils/experiments.py`. Further, the Python program `utils/extract_script.py` extracts a CirKit script file from the the log that can be run in batch mode. This can be helpful when logging an interactive session and then rerunning the commands:

    $ cirkit -l session.log
    cirkit> read_aiger file.aig
    cirkit> ps -a
    ...
    cirkit> quit
    $ utils/extract_script.py session.log > session.cs
    $ cirkit -f session.cs

For performing experimental evaluations, the following workflow is suggested. Create two Python programs (or any other programming language) called `make_script.py` and `make_table.py`. The program `make_script.py` writes a CirKit script. The program `make_table.py` reads the log file created for the script and prints out a table:

    $ ./make_script.cs experiments.cs
    $ cirkit -f experiments.cs -l experiments.log
    $ ./make_table.cs experiments.log

## Interfacing with ABC