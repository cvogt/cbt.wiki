# FAQ

### How to access command line arguments in a task?

Use `context.args` which is a `Seq[String]` containing the command line arguments you gave to the task.

`cbt foo a b c d e` with `def foo = context.args.mkString(",")` will print `a,b,c,d,e`.

In the future we may support [typed access](https://github.com/cvogt/cbt/issues/172).
