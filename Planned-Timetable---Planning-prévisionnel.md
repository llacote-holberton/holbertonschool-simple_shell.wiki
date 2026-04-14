Days will be from April 13th to April 21th
* Day 1: discovering project, functional scope, technical constraints, assimilating core concepts (part 1)
* Day 2: first draft of FlowChart, first projection on functions and file splits, assimilating core concepts (part 2)
* Day 3: making a detailed task list for v0.5, creating the process skeleton with "placeholders" for the subparts and edge cases.
* Day 4: implementing the case "absolute path, no arguments", with exit + correct error management + initializing test suite.
* Day 5: implementing the case "relative path, needing to use PATH", with correct error management + adequate unit tests.
* Day 6: full tests course + documentation structuration.
* Day 7: BREAK! BECAUSE IT MATTERS.
* Day 8: code finetuning + documentation fine-tuning.

Tasks
1. Create orchestration skeleton
   * Get state "is_interactive".
   * Initiate the loop.
   * Create the "loop manager" function
   * Create a temporary "all in one process execution" function
   * Implement 
2. Implement string utils
   * String duplication (for strtok, avoid ownership ambiguity)
   * String comparison (for built-ins)
   * String search
3. Implement string tokenization
   * Helper function to "clean" input (remove \t \n other?)
   * Helper function to "get tokens count and allocate array of pointers"
   * Helper function to "actually parse string and fill up array"
   * Helper function to validate that an array forms a valid command ??
   * "Tokenization orchestrator" function.
4. Implement command search
   * Helper function "check valid command" (path exists + is not dir + is executable)
   * Helper function "get paths list" (grab PAH from array, DUPLICATE it, strtok it on ':' get array of paths)
   * Case "absolute path"
5. Implement command execution
   * Helper function to display X or Y error message in case of child failure
   * "Execution orchestrator" function. 
6. Implement error manager
   * Define a structure with "code" and "template"
   * Implement a helper which makes the association and replacement.
   * Implement the "public-facing" function which is called by the rest.
