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

- Jump to function definition: When the cursor is at an expression and the analysis has found that the expression can have a function value, we can jump to the definition site of the function by pressing `Alt-.`. For example, in the following screenshot, we can jump from the call site to the definition site. 
 - ![image](https://cloud.githubusercontent.com/assets/10084341/11805083/76588b88-a34c-11e5-976f-18150be77f84.png)


- Highlight escaping statements

- Auto-completion

- Show type information

- Show argument hints