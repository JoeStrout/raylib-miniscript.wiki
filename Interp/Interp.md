## Interp

|Name | Parameters | Purpose |
|-----|------------|---------|
|[create](Interp.create) | |create a new child interpreter, with empty globals |
|[createTrusted](Interp.createTrusted) |**source**="", **sourceName**="" |create the trusted interpreter: at most one per process, before the sandbox latch only.  It runs `source` with empty globals, unrestricted by the sandbox, and draws each frame just before it is presented.  Talk to it with post and takeMessages |
|[post](Interp.post) |**message**="" |send a string message to the trusted interpreter, which reads it with env.takeMessages; returns false if too many are waiting |
|[takeMessages](Interp.takeMessages) | |return and clear the list of string messages the trusted interpreter has sent with env.post |
|[dispose](Interp.dispose) | |release this interpreter and its VM (an error if it is currently running) |
|[setGlobal](Interp.setGlobal) |**name**="", **value** |set one global in the child |
|[getGlobal](Interp.getGlobal) |**name**="" |read one global back out of the child |
|[globalMap](Interp.globalMap) | |the child's globals map itself (not a copy); changes to it are changes to the child's globals |
|[setGlobals](Interp.setGlobals) |**map** |bulk-seed the child's globals from a map (typically the caller's `globals`); returns the number of names copied |
|[load](Interp.load) |**source**="", **sourceName**="" |load and compile a program into the child, with empty globals; sourceName is used in error messages.  Check `error` for a compile error, and runUntilDone to run it |
|[loadKeepingGlobals](Interp.loadKeepingGlobals) |**source**="" |as load, but the child keeps the globals it already has |
|[replLine](Interp.replLine) |**line**="", **seconds**=0.03, **summarizeMaps**=0 |feed one REPL line to the child, and run it for up to `seconds`; if it is not finished by then, keep calling runUntilDone.  With `summarizeMaps`, a non-empty map result is output as a summary, not in full |
|[needMoreInput](Interp.needMoreInput) | |true when the last replLine left a block open |
|[runUntilDone](Interp.runUntilDone) |**seconds**=0.03 |run the child for up to `seconds`; returns true if it finished |
|[done](Interp.done) | |true when the child has nothing left to run |
|[running](Interp.running) | |true while the child still has code to run (the inverse of done) |
|[stop](Interp.stop) | |interrupt the child (like pressing ctrl-C) |
|[exitRequested](Interp.exitRequested) | |true if the child called `exit` |
|[restartRequested](Interp.restartRequested) | |true if the child called `restart`; it has stopped, and restarting is up to you |
|[exitCode](Interp.exitCode) | |the result code the child passed to `exit`, or 0 |
|[error](Interp.error) | |the child's last error as a string, or null |
|[stackTrace](Interp.stackTrace) | |stack trace of the child's last error, as a list of strings captured where the error was raised (null for a compile error, or if there is no error) |
|[lastResult](Interp.lastResult) | |value of the last bare expression a replLine evaluated (also in the child's `_`) |
|[standardOutput](Interp.standardOutput) | |function called as f(s, lineBreak) with whatever the child prints; null (the default) buffers it for takeOutput |
|[standardOutput=](Interp.standardOutput=) |**value** |set standardOutput (p.standardOutput = @f) |
|[errorOutput](Interp.errorOutput) | |function called as f(s, lineBreak) with the child's error messages; null (the default) drops them (see error) |
|[errorOutput=](Interp.errorOutput=) |**value** |set errorOutput (p.errorOutput = @f) |
|[implicitOutput](Interp.implicitOutput) | |function called as f(s, lineBreak) with the result of a REPL command, formatted; null (the default) buffers it for takeOutput |
|[implicitOutput=](Interp.implicitOutput=) |**value** |set implicitOutput (p.implicitOutput = @f) |
|[takeOutput](Interp.takeOutput) | |return and clear whatever the child has printed since the last call (null if nothing) |

