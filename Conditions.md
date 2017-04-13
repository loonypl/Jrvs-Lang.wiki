# Conditions and their usage

Every condition should be written to `.jrvs` script file.
Conditions can change their form/pattern.

### - If
* **Executor:** `amao.proj.jrvs.script.scripter.script.runner.ScriptRunner.class`
* **Pattern:** `if ['<arg-1>' '<arg-2>'] [<effects (splitted by ', '>]`
* **Description:** When <arg-1> equals <arg-2> Jrvs runs given effects.
* **Example:** `if ['test' 'test'] [console 'arg-1 equals arg-2']`
* **Example description:** `test` equals `test` so Jrvs sends `arg-1 equals arg-2` message to console.

### - !If
* **Executor:** `amao.proj.jrvs.script.scripter.script.temp.ScriptRunner.class`
* **Pattern:** `!if ['<arg-1>' '<arg-2>'] [<effects (splitted by ', '>]`
* **Description:** When <arg-1> doesn't equals <arg-2> Jrvs runs given effects.
* **Example:** `!if ['test' 'test2'] [console 'arg-1 doesn't equals arg-2']`
* **Example description:** `test` doesn't equals `test2` so Jrvs sends `arg-1 doesn't equals arg-2` message to console.