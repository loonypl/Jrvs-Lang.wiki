# Effects and their usage

Every effects should be written to `.jrvs` script file.
Effects can change their form/pattern.
There will be more effects in the future.

### - Console
* **Executor:** `amao.proj.jrvs.script.scripter.script.executors.effects.system.Console.class`
* **Pattern:** `console.[%%]`
* **Description:** Sends output message from 'System.out' to console.
* **Example:** `console 'testing console effect'`
* **Example description:** Writes `testing console effect` on console.

### - Create file
* **Executor:** `amao.proj.jrvs.script.scripter.script.executors.effects.file.Create.class`
* **Pattern:** `create file.[%%]`
* **Description:** Creates file in given destination.
* **Example:** `create file 'D:/Jrvs Script/test.jrvs'`
* **Example description:** Creates file `test.jrvs` in `D:/Jrvs Script/`.

### - Delete file
* **Executor:** `amao.proj.jrvs.script.scripter.script.executors.effects.file.Delete.class`
* **Pattern:** `delete file.[%%]`
* **Description:** Deletes file from given destination.
* **Example:** `delete file 'D:/Jrvs Script/test.jrvs'`
* **Example description:** Deletes file `test.jrvs` from `D:/Jrvs Script/`.

### - Write file
* **Executor:** `amao.proj.jrvs.script.scripter.script.executors.effects.file.Write.class`
* **Pattern:** `write file.[%% %%]`
* **Description:** Writes text into given file.
* **Example:** `write file 'D:/Jrvs Script/test.jrvs' 'test'`
* **Example description:** Writes `test` in `test.jrvs` file from `D:/Jrvs Script/`.

### - Create folder
* **Executor:** `amao.proj.jrvs.script.scripter.script.executors.effects.folder.Create.class`
* **Pattern:** `create folder.[%%]`
* **Description:** Creates folder in given destination.
* **Example:** `create folder 'D:/Jrvs Script/'`
* **Example description:** Creates folder `Jrvs Script` on `D:` disk.

### - Delete folder
* **Executor:** `amao.proj.jrvs.script.scripter.script.executors.effects.folder.Delete.class`
* **Pattern:** `delete folder.[%%]`
* **Description:** Deletes folder from given destination.
* **Example:** `delete folder 'D:/Jrvs Script/'`
* **Example description:** Deletes folder `Jrvs Script` from `D:` disk.

### - Wait and execute
* **Executor:** `amao.proj.jrvs.script.scripter.script.executors.effects.program.Wait.class`
* **Pattern:** `wait and execute.[%% %%]`
* **Description:** Executes command (effect) after a given time (in seconds).
* **Example:** `wait and execute '5' 'console .test.'` (!)
* **Example description:** Deletes folder `Jrvs Script` from `D:` disk.
* (!) `.` means `'` - Jrvs will replace it automatically.

### - Exit program
* **Executor:** `amao.proj.jrvs.script.scripter.script.executors.effects.program.Exit.class`
* **Pattern:** `exit program.`
* **Description:** Exits program.
* **Example:** `exit program`
* **Example description:** Exits program with `-1` code.