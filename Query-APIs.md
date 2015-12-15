Once we have analyzed a program and get the `result` from `getAnalysisResult`, we can obtain useful information from `result` by using several APIs.

### Queries to calcium and its responses
- `findVarRefsAt(result.AST, pos)` : 
- `findEscapingStatements`
- `findThisExpressions`
- `getTypeData`
- `getFnTypeStructuresAt`
- `getDefinitionSitesAt`
- `getCompletionAtPos`