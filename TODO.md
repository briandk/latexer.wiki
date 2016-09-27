- Need exception handling for loading in YAML data
- If no `bibliography` metadata field is defined and a user tries to start a cite with `[@`, they'll get this error:

```
path.js:7
 Uncaught TypeError: Path must be a string. Received undefinedassertPath @ path.js:7
resolve @ path.js:1188
module.exports.FindLabels.getAbsolutePath @ find-labels.coffee:28
module.exports.CiteView.getBibFiles @ cite-view.coffee:79
module.exports.CiteView.getCitations @ cite-view.coffee:50
module.exports.CiteView.show @ cite-view.coffee:21
module.exports.LatexerHook.refCiteCheck @ latexer-hook.coffee:59
module.exports.LatexerHook.editorHook @ latexer-hook.coffee:96
(anonymous function) @ latexer-hook.coffee:40
module.exports.Emitter.simpleDispatch @ /Applications/Atom.app/Contents/Resources/app.asar/node_modules/text-buffer/node_modules/event-kit/…:25
module.exports.Emitter.emit @ /Applications/Atom.app/Contents/Resources/app.asar/node_modules/text-buffer/node_modules/event-kit/…:129
(anonymous function) @ /Applications/Atom.app/Contents/Resources/app.asar/node_modules/text-buffer/lib/text-buffer.js:1429
```

Follow the top line of that stack trace and figure out graceful exception-handling behavior for this failure case
