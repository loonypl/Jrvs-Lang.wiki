# Expressions and their usage

Every expression should be written to `.jrvs` script file.
Expressions can change their form/pattern.
There will be more expressions in the future.

### - Get time
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.time.Get.class`
* **Pattern:** `get time`
* **Description:** Returns time (in format HH:MM).
* **Example:** `console '%get time%'`
* **Example description:** Writes `20:43` on console.

### - Get time minute
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.time.Minute.class`
* **Pattern:** `get time minute`
* **Description:** Returns time minute.
* **Example:** `console '%get time minute%'`
* **Example description:** Writes `43` on console.

### - Get time hour
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.time.Hour.class`
* **Pattern:** `get time hour`
* **Description:** Returns time hour.
* **Example:** `console '%get time hour%'`
* **Example description:** Writes `20` on console.

### - Get date
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.date.Get.class`
* **Pattern:** `get date`
* **Description:** Returns date (in format DD:MM:YYYY).
* **Example:** `console '%get date%'`
* **Example description:** Writes `27.3.2017` on console.

### - Get date month numeric
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.date.MonthNumeric.class`
* **Pattern:** `get date month numeric`
* **Description:** Returns month (number).
* **Example:** `console '%get date month numeric%'`
* **Example description:** Writes `3` on console.

### - Get date month text
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.date.MonthText.class`
* **Pattern:** `get date month text`
* **Description:** Returns month (text/name).
* **Example:** `console '%get date month text%'`
* **Example description:** Writes `march` on console.

### - Get date day
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.date.Day.class`
* **Pattern:** `get date day`
* **Description:** Returns day of month.
* **Example:** `console '%get date day%'`
* **Example description:** Writes `27` on console.

### - Get date year
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.date.Year.class`
* **Pattern:** `get date year`
* **Description:** Returns year (number).
* **Example:** `console '%get date year%'`
* **Example description:** Writes `2017` on console.

### - Get folders of
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.folder.FoldersOf.class`
* **Pattern:** `get folders of.[%%]`
* **Description:** Returns file names from given directory.
* **Example:** `console '%get folders of "D:/IdeaProjects/"%'` (!)
* **Example description:** Writes file names from given directory on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Get first letter of
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.string.First.class`
* **Pattern:** `get first letter of.[%%]`
* **Description:** Returns first letter of given string.
* **Example:** `console '%get first letter of "test"%'` (!)
* **Example description:** Writes 't' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Get last letter of
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.string.Last.class`
* **Pattern:** `get last letter of.[%%]`
* **Description:** Returns last letter of given string.
* **Example:** `console '%get last letter of "test"%'` (!)
* **Example description:** Writes 't' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Substrings between
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.string.Between.class`
* **Pattern:** `substrings between.[%% %% %% %%]`
* **Description:** Returns specific substring.
* **Example:** `console '%substrings between "string" "s" "g" "0"%'` (!)
* **Example description:** Writes 'trin' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Count in string
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.string.Count.class`
* **Pattern:** `count in string.[%% %%]`
* **Description:** Returns amount of specific char in given string.
* **Example:** `console '%count in string "ala have cat" "a"%'` (!)
* **Example description:** Writes '4' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Amount of letters in string
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.string.CountAll.class`
* **Pattern:** `amount of letters in string.[%%]`
* **Description:** Returns amount of chars in given string.
* **Example:** `console '%amount of letters in string "test"%'` (!)
* **Example description:** Writes '4' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Get random letter
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.string.RandomLetter.class`
* **Pattern:** `get random letter.`
* **Description:** Returns random letter from (EN) alphabet.
* **Example:** `console '%get random letter%'` (!)
* **Example description:** Writes 'z' (for ex.) on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Get random integer between
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.integer.RandomBetween.class`
* **Pattern:** `get random integer between.[%% %%]`
* **Description:** Returns random integer from between given bounds.
* **Example:** `console '%get random integer between "10" "50"%'` (!)
* **Example description:** Writes '41' (for ex.) on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Get random integer
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.integer.Random.class`
* **Pattern:** `get random integer.`
* **Description:** Returns random integer.
* **Example:** `console '%get random integer%'` (!)
* **Example description:** Writes '666' (for ex.) on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Get random double
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.integer.familiar.DoubleRandom.class`
* **Pattern:** `get random double.`
* **Description:** Returns random double.
* **Example:** `console '%get random double%'` (!)
* **Example description:** Writes '666.666' (for ex.) on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Plus integer
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.integer.Plus.class`
* **Pattern:** `plus integer.[%% %%]`
* **Description:** Returns result.
* **Example:** `console '%plus integer "1" "1"%'` (!)
* **Example description:** Writes '2' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Minus integer
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.integer.Minus.class`
* **Pattern:** `minus integer.[%% %%]`
* **Description:** Returns result.
* **Example:** `console '%minus integer "1" "1"%'` (!)
* **Example description:** Writes '0' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Multiply integer
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.integer.Multiply.class`
* **Pattern:** `multiply integer.[%% %%]`
* **Description:** Returns result.
* **Example:** `console '%multiply integer "1" "1"%'` (!)
* **Example description:** Writes '1' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Divide integer
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.integer.Divide.class`
* **Pattern:** `divide integer.[%% %%]`
* **Description:** Returns result.
* **Example:** `console '%divide integer "1" "1"%'` (!)
* **Example description:** Writes '1' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Plus double
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.integer.familiar.DoublePlus.class`
* **Pattern:** `plus double.[%% %%]`
* **Description:** Returns result.
* **Example:** `console '%plus double "1.0" "1.5"%'` (!)
* **Example description:** Writes '2.5' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Minus double
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.integer.familiar.DoubleMinus.class`
* **Pattern:** `minus double.[%% %%]`
* **Description:** Returns result.
* **Example:** `console '%minus double "1.0" "1.5"%'` (!)
* **Example description:** Writes '-0.5' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Multiply double
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.integer.familiar.DoubleMultiply.class`
* **Pattern:** `multiply double.[%% %%]`
* **Description:** Returns result.
* **Example:** `console '%multiply double "1.0" "1.5"%'` (!)
* **Example description:** Writes '1.5' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Divide double
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.integer.familiar.DoubleDivide.class`
* **Pattern:** `divide double.[%% %%]`
* **Description:** Returns result.
* **Example:** `console '%divide double "2.0" "1.0"%'` (!)
* **Example description:** Writes '2.0' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.