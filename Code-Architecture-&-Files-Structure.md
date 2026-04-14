# Overview

This will hold our brainstorm on how to organize logic into functions and functions into files.

## FUNCTIONS BRAINSTORM

Many functions will need to be recreated as we are NOT authorized to directly use the ones from the standard library.

Notably string manipulation functions
strdup -> Required to avoid ownership ambiguity (copying strings read from input, copying output from subcommand?)
strcmp -> Comparing strings to check which command is requested (or if a command is in PATH?)
atoi -> "Upcasting" numbers into characters for print ?

## Files Structure
- Shell.h: all prototypes.
- Main.c: orchestrator
- Str_utils: all functions for string manipulation: duplicate, compare, search character.
- Builtins: all builtins (env, exit)
- Errors: error management (generate appropriate messages depending on how and when code failed)
- Tokenizer: file for the process of parsing a line into array of strings
(- Prompt: read_line display_prompt possibly in dedicated file).
- Search / Path: processing search of a command by absolute path or in PATH.
- Process_management: function to create fork, execute command