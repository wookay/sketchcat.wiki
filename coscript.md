`coscript`

```
var sketchApp = COScript.app("Sketch")
var codeToRun = "context.document.showMessage('Hello, World!')"
sketchApp.delegate().runPluginScript_name(codeToRun, "coscript Demo")
```