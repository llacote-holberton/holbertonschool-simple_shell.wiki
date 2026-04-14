## Overview

This page will list all choices made during development which had impact on how the program behaves or how its architecture was designed.

## TEMPLATE
Copy/paste and modify.

### ADR-XXX (YYYY-MM-DD) - Title
- **Context**: what part of architecture design / functional behaviour is this about.
- **Options**: which were the different approaches/choices.
- **Decision**: describe decision in a short paragraph (ideally 1 sentence).  
- **Consequences**: impacts and potential benefits/drawbacks/compromises.

## List

### ADR-001 (2026-04-14) - Non-support of execution with arguments in v1.
- **Context**: main execution level, having program launched with arguments (ex "./hsh ls -l /tmp")
- **Options**: 1: "support" this way of running (requiring extra processing, not in mandatory scope). 2. Do not support.
- **Decision**: WILL NOT SUPPORT in v1 as this is an awkward way to run an interactive shell and would require extra effort.  
- **Consequences**: This kind of program execution will simply ignore those arguments in V1. Decision will be challenged if we have time left before deadline.

### ADR-002 (2026-04-14) - Non-check of PATH in main() process.
- **Context**: main execution level, considering that environment variables are provided.
- **Options**: 1: Immediately check if a PATH variable is present. 2. Delegate to the "search command" subpart.
- **Decision**: Will delegate to search command as it is not strictly speaking required for shell to work (just makes it restrictive in behaviour since meaning user needs to put absolute path).
- **Consequences**: Main() will just need to ensure that its argument envp is propagated as needed to reach the program charged to drill it for PATH.

### ADR-003 (2026-04-14) - Making the main loop "while TRUE then BREAK when readline ends/fail"
- **Context**: Function dedicated to managing the interactive mode loop.
- **Options**: 1. Make a first read with getline then "read while getline return different from -1". 2. Make a "always true loop" and manually break as soon as getline returns -1.
- **Decision**: Went for the "WHILE 1" approach. 
- **Consequences**: it is slightly less rigorous conceptually but has the merit of simplyfing code (no "first initializing outside of loop"). Especially since it will work the same with a non-interactive run (first loop cycle getline will read what was piped into it stopping at newline, second cycle will read nothing so will stop run).

### ADR-004 (2026-04-14) - Making the loop manager function return parsed line instead of getline's return code
- **Context**: Function dedicated to managing the interactive mode loop.
- **Options**: 1. "Bubble up" getline return directly. 2. Return the read string or NULL if getline return is -1.
- **Decision**: Went for the return read line directly.
- **Consequences**: it is easier in terms of architecture and normally does not change anything in logical architecture as long as main() properly "cleans and exit" when getting "NULL string" as if it had received (-1 return code) in the other approach.

### ADR-005 (2026-04-14) - Creating an intermediate orchestrator which just handles information passthrough.
- **Context**: Architecture of the logic from "I got some line to examine" to "I finished running command if it existed".
- **Options**: 1. Try to make an all-in-one. 2. Try to make separate functions called in main. 3. Have a function which just calls the separate ones.
- **Decision**: Went for the 3. Intermediate orchestrator because 1 could not fit ever in 40 lines and 2 was barely better.
- **Consequences**: The intermediate process will just hold the "results" of the "level 3 ones" meaning "array of tokens", "command fullpath" and "return codes of subfunctions". In particular this function won't make any string duplication.