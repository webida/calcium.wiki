We developed an IDE plugin that uses calcium to provide content assist for JavaScript, which you can find at [calcium plugin for webida](https://github.com/webida/webida-client/tree/master/apps/ide/src/plugins/webida.editor.code-editor.content-assist.calcium).
## Assist features
The assist features of the plugin are
- Rename variables : When the cursor is at a variable, we can rename all the occurrences of the variable via a simple dialog.

- Select same variables: When the cursor is at a variable, we can select all the occurrences of the variable using multiple selection. See the following screenshot for the result of selecting occurrences of variable `clear`.
 - ![](https://cloud.githubusercontent.com/assets/10084341/11804427/0fd551ac-a347-11e5-9dd5-0151b0b01ef9.png)

- Highlight same variables : When the cursor is a variable, the plugin automatically highlights all the occurrences of the variable. It helps find the variable when scope gets complicated. For example, see
 - ![image](https://cloud.githubusercontent.com/assets/10084341/11804831/0d67e45e-a34a-11e5-8e6b-8de4ac0fe8c6.png)

- Highlight same this keywords : When the cursor is at `this` keyword, the plugin automatically highlights all the occurrences of the same `this` and the owning function's `function` keyword. Especially when ordinary function and arrow functions are mixed, this feature helps find the equivalent `this`s and the owning function of `this`. For example, see
 - ![image](https://cloud.githubusercontent.com/assets/10084341/11804708/293807a0-a349-11e5-808c-c0d78153390e.png)

- Jump to function definition : When the cursor is at an expression and the analysis has found that the expression can have a function value, we can jump to the definition site of the function by pressing `Alt-.`. For example, in the following screenshot, we can jump from the call site to the definition site. 
 - ![image](https://cloud.githubusercontent.com/assets/10084341/11805083/76588b88-a34c-11e5-976f-18150be77f84.png)
 - Currently, we jump only within a single file.

- Highlight escaping statements : The plugin highlights escaping statements for a function block or a try block when the cursor is at `throw`, `function` or `return` keywords. This feature helps examine the overall execution flow related to such keywords. Though this feature is taken from WebStorm, we tried to be more precise on throw statements and catch blocks. For example, see 
 - ![image](https://cloud.githubusercontent.com/assets/10084341/11805515/9d014182-a34f-11e5-9a0a-fc28eb59f6a4.png)

- Auto-completion : Calcium plugin provides auto-completion of variable names and property names. When the cursor is at a position of property, it looks into the types of receiver and shows the property names as the completion candidate. At other position, it looks into the scope structure and provides the valid variables as the candidate.  
 - ![image](https://cloud.githubusercontent.com/assets/10084341/11805671/14d0fb84-a351-11e5-8975-a8900d2cc8b7.png)

- Show type information : When we select a region and press `ctrl-I`, the plugin shows the type of the selected expression. 
 - ![image](https://cloud.githubusercontent.com/assets/10084341/11805893/c522e5c8-a352-11e5-8978-57281ae7edaa.png)

- Show argument hints : Calcium plugin automatically shows argument hints when the cursor is at arguments of call expression. It additionally emphasizes n-th parameter name when the cursor is at the position of n-th argument.
 - ![image](https://cloud.githubusercontent.com/assets/10084341/11806063/e126af06-a353-11e5-887a-a98dee87ac3a.png)
 