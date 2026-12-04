*This project has been created as part of the 42 curriculum by mdaghouj, rben-ais.*

# Shellnobyl

## Description

Shellnobyl is a Unix shell written in C for the 42 Minishell project at 1337. It reads a command line, resolves quotes and variables, and runs builtins or external programs. The project explores how a shell uses processes, pipes, and file descriptors to connect commands while keeping track of its own working directory, environment, and exit status.

## Instructions

Build from the repository root on a Unix-like system with Make, a C compiler with AddressSanitizer support, and the GNU Readline headers and library installed.

```sh
make
./minishell
```

Type commands at the prompt. Use the arrow keys to recall previous commands. Type `exit` or press **Ctrl-D** at an empty prompt to leave the shell.

To enable the bonus wildcard expansion, run `make bonus` from your terminal, then launch `./minishell` again. Both builds produce the same executable. Use `make re` to rebuild the mandatory version, `make clean` to remove object files, or `make fclean` to remove the executable as well.

If Readline is installed outside your compiler’s search paths, override the Makefile’s campus-specific paths. For a Homebrew installation, use:

```sh
make INCLUDE_RL="-I$(brew --prefix readline)/include" \
     LIB_RL="-L$(brew --prefix readline)/lib -lreadline"
```

## Usage

Try these commands inside Minishell:

```sh
export PROJECT=Shellnobyl
echo "$PROJECT" | tr a-z A-Z
false
echo $?
```

The pipeline prints `SHELLNOBYL`. The final command prints `1`, the exit status of `false`. To try the bonus build from the repository root, run `echo Make*` at the Minishell prompt. It expands to `Makefile`.

## Features

| Area | Supported behavior |
| --- | --- |
| Commands | Run executables by name through `PATH`, or specify a relative or absolute path. |
| Builtins | `echo` (including `-n`), `cd`, `pwd`, `export`, `unset`, `env`, and `exit`. |
| Quoting and expansion | Single quotes preserve literal text. Double quotes allow variable expansion. Use `$NAME` for an environment variable and `$?` for the last exit status. |
| Input and output | Connect commands with pipes. Read from a file with `<`, write with `>`, append with `>>`, or read a heredoc with `<<`. |
| Interactive input | Readline provides line editing and history. Ctrl-C interrupts the current input, including a heredoc. |
| Bonus | Expand `*` against entries in the current directory. The matcher skips names beginning with a dot. |

## Implementation

Follow a command from input to execution in the [shell entry point](mandatory/src/minishell.c). The [parser and expansion routines](mandatory/src/parsing/) turn tokens into commands, expand arguments, remove quotes, and prepare heredocs. The [executor](mandatory/src/execution/) applies redirections, sets up pipes, and dispatches builtins and external programs. The [bonus expansion routines](bonus/src/parsing/expansion/) add wildcard matching for arguments and redirection targets.

## Resources

- For the assignment, permitted functions, and evaluation criteria, see the [Minishell subject](subject/en.subject.pdf).
- For shell quoting, pipelines, redirections, and exit status, see the [POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html).
- For the prompt’s line-editing and keyboard behavior, see the [GNU Readline manual](https://tiswww.case.edu/php/chet/readline/readline.html).

**AI use.** An AI assistant helped rewrite this README, checked the feature descriptions against the C source and Makefile, and ran the build commands and usage examples for both variants.
