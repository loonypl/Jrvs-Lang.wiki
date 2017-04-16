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

### - Get char at
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.string.CharAt.class`
* **Pattern:** `get char at.[%% %%]`
* **Description:** Returns char at given index.
* **Example:** `console '%get char at "2" "jrvs"%'` (!)
* **Example description:** Writes 'v' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Replace all
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.string.ReplaceAll.class`
* **Pattern:** `replace all.[%% %% %%]`
* **Description:** Replaces (every) given char sequence in string.
* **Example:** `console '%replace all "a" "o" "ala have cat"%'` (!)
* **Example description:** Writes 'olo hove cot' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Get md5 hash of
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.string.HashMd5.class`
* **Pattern:** `get md5 hash of.[%%]`
* **Description:** Returns string hashed with md5.
* **Example:** `console '%get md5 hash of "test"%'` (!)
* **Example description:** Writes '098f6bcd4621d373cade4e832627b4f6' on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Get OS name
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.system.Name.class`
* **Pattern:** `get os name.`
* **Description:** Returns OS name.
* **Example:** `console '%get os name%'` (!)
* **Example description:** Writes 'Windows 10' (for ex.) on console.
* (!) `"` means `'` - Jrvs will replace it automatically.

### - Get OS version
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.system.Version.class`
* **Pattern:** `get os version.`
* **Description:** Returns OS version.
* **Example:** `console '%get os version%'` (!)
* **Example description:** Writes '10.0' (for ex.) on console.
* (!) `"` means `'` - Jrvs will replace it automatically

### - Get OS architecture
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.system.Architecture.class`
* **Pattern:** `get os architecture.`
* **Description:** Returns OS architecture.
* **Example:** `console '%get os architecture%'` (!)
* **Example description:** Writes 'amd64' (for ex.) on console.
* (!) `"` means `'` - Jrvs will replace it automatically

### - Get user dir
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.system.user.Dir.class`
* **Pattern:** `get user dir.`
* **Description:** Returns users working directory.
* **Example:** `console '%get user dir%'` (!)
* **Example description:** -.
* (!) `"` means `'` - Jrvs will replace it automatically

### - Get user home
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.system.user.Home.class`
* **Pattern:** `get user home.`
* **Description:** Returns users home directory.
* **Example:** `console '%get user home%'` (!)
* **Example description:** -.
* (!) `"` means `'` - Jrvs will replace it automatically

### - Get user name
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.system.user.Name.class`
* **Pattern:** `get user name.`
* **Description:** Returns users name.
* **Example:** `console '%get user name%'` (!)
* **Example description:** Writes 'krzysek' (for ex.) on console.
* (!) `"` means `'` - Jrvs will replace it automatically

### - Get java dir
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.java.Dir.class`
* **Pattern:** `get java dir.`
* **Description:** Returns installation folder of JRE.
* **Example:** `console '%get java dir%'` (!)
* **Example description:** -.
* (!) `"` means `'` - Jrvs will replace it automatically

### - Get java vendor
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.java.Vendor.class`
* **Pattern:** `get java vendor.`
* **Description:** Returns JRE's vendor.
* **Example:** `console '%get java vendor%'` (!)
* **Example description:** Writes 'Oracle Corporation' on console.
* (!) `"` means `'` - Jrvs will replace it automatically

### - Get java vendor url
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.java.VendorUrl.class`
* **Pattern:** `get java vendor url.`
* **Description:** Returns JRE's vendor url.
* **Example:** `console '%get java vendor url%'` (!)
* **Example description:** Writes 'http://java.oracle.com/' on console.
* (!) `"` means `'` - Jrvs will replace it automatically

### - Get java version
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.java.Version.class`
* **Pattern:** `get java version.`
* **Description:** Returns JRE's version.
* **Example:** `console '%get java version%'` (!)
* **Example description:** Writes '1.8.0_65' on console.
* (!) `"` means `'` - Jrvs will replace it automatically

### - Get Jrvs version
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.jrvs.Version.class`
* **Pattern:** `get jrvs version.`
* **Description:** Returns Jrvs version.
* **Example:** `console '%get jrvs version%'` (!)
* **Example description:** Writes '21bf69d359e6da0399f7eec237e2af7e' on console.
* (!) `"` means `'` - Jrvs will replace it automatically

### - Get Jrvs vendor
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.jrvs.Vendor.class`
* **Pattern:** `get jrvs vendor.`
* **Description:** Returns Jrvs vendor.
* **Example:** `console '%get jrvs vendor%'` (!)
* **Example description:** Writes 'Amao Corp.' on console.
* (!) `"` means `'` - Jrvs will replace it automatically

### - Get Jrvs vendor url
* **Executor:** `amao.krzysek.lang.jrvs.collections.executors.expressions.jrvs.VendorUrl.class`
* **Pattern:** `get jrvs vendor url.`
* **Description:** Returns Jrvs vendor url.
* **Example:** `console '%get jrvs vendor url%'` (!)
* **Example description:** Writes 'http://www.amao.pl' on console.
* (!) `"` means `'` - Jrvs will replace it automatically