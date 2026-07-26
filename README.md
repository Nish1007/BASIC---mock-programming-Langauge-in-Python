# BASIC — A Toy Programming Language in Python

A small interpreted language, implemented from scratch in Python: hand-written lexer, recursive-descent parser, and tree-walking interpreter. No external dependencies.

## Files

- `basic.py` — the language itself: lexer, parser, AST nodes, interpreter, and built-in functions.
- `shell.py` — interactive REPL. Run this to start typing code.
- `strings_with_arrows.py` — helper that renders the `^^^^` underline under errors in the source line.

## Running it

Requires Python 3. No pip installs needed.

```
python shell.py
```

You'll get a `basic >` prompt. Type an expression or statement and press enter.

```
basic > 1 + 2 * 3
7
basic > VAR name = "world"
"world"
basic > PRINT("hello " + name)
hello world
NULL
```

You can also run a `.basic` script file from within the shell using the built-in `RUN` function:

```
basic > RUN("myscript.basic")
```

## Language features

**Variables**
```
VAR x = 10
VAR y = x + 5
```

**Numbers and strings**
```
VAR pi = 3.14159
VAR greeting = "hi there"
VAR shout = "ha" * 3        # "hahaha"
```

**Comparisons and boolean logic**
```
5 == 5
5 != 3
1 < 2 AND 3 > 2
NOT 0
```

**If / elif / else**
```
VAR age = 20
IF age < 13 THEN
  PRINT("kid")
ELIF age < 20 THEN
  PRINT("teen")
ELSE
  PRINT("adult")
END
```
A single-line form also works: `IF age < 13 THEN PRINT("kid") ELSE PRINT("adult")`

**For loops**
```
FOR i = 0 TO 10 THEN
  PRINT(i)
END

FOR i = 10 TO 0 STEP -1 THEN PRINT(i)
```

**While loops**
```
VAR i = 0
WHILE i < 5 THEN
  PRINT(i)
  VAR i = i + 1
END
```

**Functions** (multi-line, or one-line with `->`)
```
FUN add(a, b)
  RETURN a + b
END

FUN square(x) -> x * x

PRINT(square(5))     # 25
PRINT(add(2, 3))      # 5
```

**Lists**
```
VAR items = [1, 2, 3]
APPEND(items, 4)       # items -> [1, 2, 3, 4]
PRINT(LEN(items))      # 4
VAR first = items / 0  # index with '/', -> 1
VAR joined = items * [5, 6]  # concatenation, -> [1,2,3,4,5,6]
```

**CONTINUE / BREAK / RETURN** work inside loops and functions as expected.

## Built-in functions and constants

| Name | Description |
|---|---|
| `PRINT(value)` | Print a value, returns `NULL` |
| `PRINT_RET(value)` | Same as `PRINT` but returns the printed string instead of `NULL` |
| `INPUT()` | Read a line of text from the user |
| `INPUT_INT()` | Read an integer from the user, re-prompting until valid |
| `CLEAR()` / `CLS()` | Clear the terminal screen |
| `IS_NUM(v)`, `IS_STR(v)`, `IS_LIST(v)`, `IS_FUN(v)` | Type checks, return `TRUE`/`FALSE` |
| `APPEND(list, value)` | Add a value to the end of a list |
| `POP(list, index)` | Remove and return the element at `index` |
| `EXTEND(listA, listB)` | Append all of `listB`'s elements onto `listA` |
| `LEN(list)` | Number of elements in a list |
| `RUN(filename)` | Execute another `.basic` script file |
| `NULL`, `TRUE`, `FALSE` | Constants (`0`, `1`, `0`) |
| `MATH_PI` | The value of π |

## Errors

Errors are reported with the file, line number, and an arrow pointing at the offending text, e.g.:

```
Illegal Character: 'q'
File <stdin>, line 1

VAR x = q
        ^
```

Runtime errors additionally print a call-stack traceback through any nested function calls.

## Notes

This was built by following the well-known "make your own programming language in Python" style tutorial pattern (lexer → parser → interpreter). It's a good reference for understanding how interpreters work, and easy to extend — the built-in function table (`global_symbol_table` at the bottom of `basic.py`) and the `BuiltInFunction.execute_*` methods are the easiest places to add new features.
