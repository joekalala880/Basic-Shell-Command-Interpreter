# myshell

A basic Unix shell in C. It reads a line, splits it on spaces, and runs the command in a child process with `fork()` and `execvp()`. `echo` is built in, and `>` sends a command's output to a file (with `dup2()`).

```
gcc myshell.c -o myshell
./myshell
myshell> ls -l > out.txt
myshell> cat out.txt
myshell> exit
```

It prints the parsed arguments before running each command. That was for debugging and I left it in.

Not supported: pipes, `<`, quotes, `cd`, or `&`. An empty line crashes it, because `args[0]` is `NULL` when it gets to `strcmp`.

The project description is in `MyShell_Project_Description.pdf`.
