# Spark Language

Spark is Koder's own micro-app language. A `.spark` file declares an app, sets variables, prints output and shows simple UI — no build step, no dependencies. Spark 2.0 adds numbers, arithmetic, conditionals and loops, while Spark 1.x programs still run unchanged.

## Example

```spark
app Counter

author "Perseu"

set counter_value = 40 + 2

if counter_value > 40
    print "The answer is here"
else
    print "Keep counting"
end

repeat 3
    print counter_value
end

show "Counter"
```

Press **Run Code** (or `Ctrl+Enter`) with a `.spark` file open. Try the bundled `workspace/counter_app.spark` sample.

## Statements

| Statement | What it does |
| --- | --- |
| `app Name` | Declares the app name |
| `author "Name"` | Declares the author |
| `set name = expression` | Assigns a variable |
| `print expression` | Writes a line to the console |
| `show "Title"` | Shows the app UI with a title |
| `if condition` … `else` … `end` | Conditional block (`else` is optional) |
| `repeat count` … `end` | Repeats the block `count` times |
| `# comment` | A comment line |

## Values and expressions

- **Numbers** — integers and decimals, with arithmetic: `+`, `-`, `*`, `/`, `%` and parentheses.
- **Strings** — double-quoted text; combine with `+`.
- **Booleans** — `true` and `false`.
- **Comparisons** — `==`, `!=`, `<`, `<=`, `>`, `>=`.
- **Logic** — `and`, `or`, `not`.

```spark
set name = "Koder"
set version = 2
print name + " " + version
if version >= 2 and name == "Koder"
    print "Welcome to Spark 2.0"
end
```

## Errors

Spark errors are reported with the line number, so you can jump straight to the problem:

```
Error on line 4: Unknown variable 'counter_vlaue'
```

## Limits

To keep runaway programs from hanging the IDE, Spark caps execution at:

- **50,000 steps** per run
- **10,000 iterations** per `repeat`
- **1,000 lines** per program

## Spark 1.x compatibility

Programs written for Spark 1.x (`app`, `author`, `set` with strings, `print`, `show`) still run in 2.0 without changes. New 2.0 features are purely additive.

## See also

- [Getting Started](Getting-Started)
- [FAQ](FAQ)
- [Home](Home)