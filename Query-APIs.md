Once we have analyzed a program and get the `result` from `getAnalysisResult`, we can obtain useful information from `result` by using several APIs.

### Queries APIs of calcium and its responses
- `findVarRefsAt(result.AST, pos)` : Given an annotated AST and a character position, `findVarRefsAt` finds the occurrences of the variable at the position. 
 - If the position is not at a variable, it returns `null`.
 - Otherwise, it returns an array of regions of the occurrences. For example, the following represents two occurrence at position 30 and 38. 
  ```javascript 
    [ {start: 30, end: 31}, {start: 38, end: 39} ]
   ```
 - The array has an additional property `varName` whose value is the variable name at the position.
 - This API is used for renaming variables, highlighting same variables, and selecting variable occurrences in Webida's calcium plugin.
- `findEscapingStatements(result.AST, pos)` : Given an annotated AST and a character position, `findEscapingStatements` finds the statements that escape the function or the statements caught by some catch block. 
 - If the position is not relevant (not on keywords like `return`, `throw` and etc.), it returns `null`.
 - Otherwise, it returns an array of regions like `findVarRefsAt` does.
- `findThisExpressions(result.AST, pos, includeFunctionKeyword)` : `findThisExpressions` finds the same occurrences of the `this` at `pos` from the AST. The return value is an array of regions similar to `findEscapingStatements`. The last parameter `includeFunctionKeyword` is a boolean value whether the array should additionally contain the region of `function` keyword that owns our interested `this`.
- `getTypeData(result.AST, result.Ĉ, startPos, endPos)` : 
- `getFnTypeStructuresAt(result.AST, result.Ĉ, pos)` : 
- `getDefinitionSitesAt(result.AST, result.Ĉ, startPos, endPos)` : 
- `getCompletionAtPos(result, pos)` : 