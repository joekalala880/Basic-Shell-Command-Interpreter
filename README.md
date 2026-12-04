# MyShell - a basic shell in C

MyShell is a small command-line shell I wrote in C, like a very simple version of bash. It shows a `myshell>` prompt, runs normal Unix commands like `ls` and `cat`, has its own `echo`, and can send a command's output to a file with `>`.

The goal was to learn what actually happens when you type a command in a terminal.

## How it works

Everything is in `myshell.c`:

1. `main()` reads a line with `fgets()`, removes the newline, and stops if you type `exit` (or press Ctrl-D).
2. `parse_command()` splits the line on spaces with `strtok()`. If it finds `>`, the next word is saved as the output file instead of being an argument.
3. `execute_command()`:
   - If there is an output file, it opens it with `open()` and uses `dup2()` to point standard output at the file, after saving the real stdout with `dup()`.
   - If the command is `echo`, it prints the arguments itself.
   - Otherwise it calls `fork()`. The child runs the command with `execvp()`, and the parent waits with `wait()`.
   - At the end it puts stdout back the way it was.

It also prints the parsed arguments before running each command. I added that for debugging and left it in.

## How to run it

```text
gcc myshell.c -o myshell
./myshell
```

## Example session

This is real output from running it:

```text
myshell> echo "Hello World"
Parsed arguments: echo "Hello World"
Number of arguments: 3
"Hello World"
myshell> echo hi > out.txt
Parsed arguments: echo hi
Number of arguments: 2
Redirecting output to: out.txt
myshell> cat out.txt
Parsed arguments: cat out.txt
Number of arguments: 2
hi
myshell> notacommand
Parsed arguments: notacommand
Number of arguments: 1
Command execution failed: No such file or directory
myshell> ls | wc -l
Parsed arguments: ls | wc -l
Number of arguments: 4
ls: -l: No such file or directory
ls: wc: No such file or directory
ls: |: No such file or directory
```

## Limitations

- No pipes. `|` is treated like a normal word, so `ls | wc -l` passes `|`, `wc` and `-l` to `ls` as file names (you can see that above).
- No quotes. The line is only split on spaces, so `echo "Hello World"` prints the quotes too.
- Pressing Enter on an empty line crashes the shell (segmentation fault), because `args[0]` is `NULL` and the code calls `strcmp()` on it.
- No input redirection (`<`), no `cd`, no running in the background with `&`.
- If you pipe commands into the shell instead of typing them, the debug lines can come out in the wrong order or twice, because `printf` output is buffered and gets copied into the child when it forks.

Things I want to add next: pipes, `<`, `cd`, `history`, and handling empty lines and quotes.

## What I learned

- How a shell runs a program: `fork()` makes a copy of the process, `execvp()` replaces the copy with the new program, and the parent waits
- How file descriptors work, and how `dup()` and `dup2()` make redirection possible
- Splitting a string in C with `strtok()` and building an argument list that ends with `NULL`
- Always check for the empty case. One empty line is enough to crash a C program.

## Credits

Written by me, Joel Kalala. `MyShell_Project_Description.pdf` has the project description.
