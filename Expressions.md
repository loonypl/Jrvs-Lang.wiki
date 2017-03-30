# Expressions and their usage

Every expression should be written to `.jrvs` script file.
Expressions can change their form/pattern.
There will be more expressions in the future.

### - Get time
* **Executor:** `amao.proj.jrvs.script.scripter.script.responders.exprs.time.Get.class`
* **Pattern:** `get time`
* **Description:** Returns time (in format HH:MM).
* **Example:** `console '%get time%'`
* **Example description:** Writes `20:43` on console.

### - Get time minute
* **Executor:** `amao.proj.jrvs.script.scripter.script.responders.exprs.time.Minute.class`
* **Pattern:** `get time minute`
* **Description:** Returns time minute.
* **Example:** `console '%get time minute%'`
* **Example description:** Writes `43` on console.

### - Get time hour
* **Executor:** `amao.proj.jrvs.script.scripter.script.responders.exprs.time.Hour.class`
* **Pattern:** `get time hour`
* **Description:** Returns time hour.
* **Example:** `console '%get time hour%'`
* **Example description:** Writes `20` on console.

### - Get date
* **Executor:** `amao.proj.jrvs.script.scripter.script.responders.exprs.date.Get.class`
* **Pattern:** `get date`
* **Description:** Returns date (in format DD:MM:YYYY).
* **Example:** `console '%get date%'`
* **Example description:** Writes `27.3.2017` on console.

### - Get date month numeric
* **Executor:** `amao.proj.jrvs.script.scripter.script.responders.exprs.date.MonthNumeric.class`
* **Pattern:** `get date month numeric`
* **Description:** Returns month (number).
* **Example:** `console '%get date month numeric%'`
* **Example description:** Writes `3` on console.

### - Get date month text
* **Executor:** `amao.proj.jrvs.script.scripter.script.responders.exprs.date.MonthText.class`
* **Pattern:** `get date month text`
* **Description:** Returns month (text/name).
* **Example:** `console '%get date month text%'`
* **Example description:** Writes `march` on console.

### - Get date day
* **Executor:** `amao.proj.jrvs.script.scripter.script.responders.exprs.date.Day.class`
* **Pattern:** `get date day`
* **Description:** Returns day of month.
* **Example:** `console '%get date day%'`
* **Example description:** Writes `27` on console.

### - Get date year
* **Executor:** `amao.proj.jrvs.script.scripter.script.responders.exprs.date.Year.class`
* **Pattern:** `get date year`
* **Description:** Returns year (number).
* **Example:** `console '%get date year%'`
* **Example description:** Writes `2017` on console.

### - Get folders of
* **Executor:** `amao.proj.jrvs.script.scripter.script.responders.exprs.folder.FoldersOf.class`
* **Pattern:** `get folders of.[%%]`
* **Description:** Returns file names from given directory.
* **Example:** `console '%get folders of .D:/IdeaProjects/.%'` (!)
* **Example description:** Writes file names from given directory on console.
* (!) `.` means `'` - Jrvs will replace it automatically.