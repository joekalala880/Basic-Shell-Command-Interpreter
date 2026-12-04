# MyShell

MyShell is a small command-line shell I developed in C. My goal was to get hands-on practice with the things a shell like bash does behind the scenes: parsing a command, creating processes, and redirecting output with system calls. It shows a `myshell>` prompt, runs normal Unix programs like `ls`, `cat` and `pwd`, has its own built-in `echo`, and can send a command's output to a file with `>`. Typing `exit` (or pressing Ctrl-D) closes it.

The whole program is in `myshell.c`, about 140 lines.

## Running it

```
gcc myshell.c -o myshell
./myshell
```

Here is a real session from the current version:

```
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
myshell> exit
```

The "Parsed arguments" lines are debug output. I added them to check how my parser was splitting each line, and I left them in.

## How it works

`main()` reads a line with `fgets()`, removes the newline, and checks for `exit`. Everything else goes to `execute_command()`.

`parse_command()` splits the line on spaces with `strtok()` and builds the `args` array that `execvp()` needs, ending with `NULL`. When it sees `>`, it doesn't add it as an argument. It saves the next word as the output file instead. If there's no file name after `>`, it prints an error and the command doesn't run.

For redirection, I open the file with `open()` and use `dup2()` to point standard output at it. Before that, I save the real standard output with `dup()`, so I can put it back after the command finishes.

`echo` is handled inside the shell. For any other command, the shell calls `fork()`. The child process runs the program with `execvp()`, and the parent waits for it with `wait()`. If `execvp()` fails, the child prints the error with `perror()` and exits.

## How it got to this version

I went through a few versions in October 2024 before this one, and I still have them on my laptop.

The earliest version I have (October 7) was more ambitious. It split the line on `|` for pipes, created a `pipe()` between each pair of commands, and handled both `>` and `<`. Pipes like `echo one two three | wc -w` worked. The problem was redirection: I was calling `dup2()` in the shell process itself instead of only in the child. After a command like `ls -l > output.txt`, the shell's own output stayed pointed at the file. I can still see it in the `output.txt` from my October 29 version: after the `ls -l` listing, the file ends with `myshell> myshell>`. The prompts were going into the file instead of the screen.

The October 29 version was a rewrite with a separate `execute_pipeline()` function that created all the pipes first, forked one child per command and closed every pipe end in the parent. Pipes still worked there, but redirection still had the same problem.

In the final version (November 1), I fixed redirection by saving standard output with `dup()` before redirecting and restoring it with `dup2()` afterwards, both for `echo` and for external commands. I also added the `echo` built-in and the check for a missing file name after `>`. This version doesn't have pipes or `<` anymore, so those are back on my to-do list.

I tested redirection with `echo`. The `output.txt` in this repo is the result of `echo "This will be saved in a file" > output.txt`. It also shows one of the limitations below: the quotes were saved too.

## Known problems

- No pipes, no `<`, no `cd`, and no background jobs with `&`.
- Quotes aren't handled. The line is only split on spaces, so `echo "Hello World"` prints the quotes too. (My project description in `MyShell_Project_Description.pdf` shows it without quotes, but that's not what the code does.)
- Pressing Enter on an empty line crashes the shell with a segmentation fault. `args[0]` is `NULL`, and the code calls `strcmp()` on it before checking.
- If commands are piped into the shell instead of typed, `echo` with `>` can print to the screen instead of the file. The output is still sitting in the `printf` buffer when standard output is put back, so it needs an `fflush(stdout)` before the restore. When you type commands normally, it works.
- The compiled `myshell` binary in the repo was built on my Mac (arm64), so compile it again on other machines.

## What I'd add next

Pipes again (the October 29 approach of creating all the pipes first worked), input redirection, `cd` as a built-in, a check for empty input, and basic quote handling.
