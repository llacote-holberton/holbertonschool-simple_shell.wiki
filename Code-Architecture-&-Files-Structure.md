# Overview

This will hold our brainstorm on how to organize logic into functions and functions into files.

## FUNCTIONS BRAINSTORM

Many functions will need to be recreated as we are NOT authorized to directly use the ones from the standard library.

Notably string manipulation functions
strdup -> Required to avoid ownership ambiguity (copying strings read from input, copying output from subcommand?)
strcmp -> Comparing strings to check which command is requested (or if a command is in PATH?)
atoi -> "Upcasting" numbers into characters for print ?
