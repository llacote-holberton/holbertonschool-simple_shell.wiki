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

