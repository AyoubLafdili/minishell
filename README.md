<div align="center">

# minishell

**A small Bash-like shell written in C.**

[![Language](https://img.shields.io/badge/Language-C-555555?style=flat-square)](#)
[![Platform](https://img.shields.io/badge/Platform-macOS-555555?style=flat-square)](#)
[![School](https://img.shields.io/badge/School-1337_·_42_Network-000000?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Completed-555555?style=flat-square)](#)

</div>

---

## 01 / Overview

`minishell` is a team project from the 1337 Common Core. We built our own Unix shell, using Bash as the reference for how it should behave.

It reads a command, parses it, and runs it with real processes, pipes and redirections.

**Supported features**

- Prompt with command history
- `'single'` and `"double"` quotes
- Environment variables: `$VAR` and `$?`
- Redirections: `<` `>` `>>` `<<`
- Pipes: `cmd1 | cmd2 | cmd3`
- Built-ins: `echo -n`, `cd`, `pwd`, `export`, `unset`, `env`, `exit`
- `Ctrl-C`, `Ctrl-D` and `Ctrl-\` handled like in Bash

## 02 / Objectives

- Write a lexer and parser from scratch
- Understand processes: `fork`, `execve`, `waitpid`
- Manage file descriptors with `pipe` and `dup2`
- Handle signals in an interactive program
- Work as a team on a shared code base

## 03 / Technical Stack

| Technology | Purpose |
|:-----------|:--------|
| C | Core implementation |
| GNU Readline | Prompt and history |
| libft | Our own C library |
| Make | Build system |

## 04 / Project Structure

```text
minishell/
├── src/            # Main loop and signals
├── parsing/        # Tokenizer, syntax check, here-doc
├── expanding/      # Variable expansion
├── build_struct/   # Builds the command list
├── execution/      # Runs commands, pipes, redirections
├── built_in/       # Built-in commands
├── env/            # Environment variables
├── libft/          # Custom C library
└── Makefile
```

## 05 / How It Works

Every line you type goes through the same steps:

```text
input ─▶ tokenize ─▶ check syntax ─▶ expand ─▶ build commands ─▶ execute
```

- **Tokenize:** splits the line into words, quotes and operators.
- **Check syntax:** catches errors like `| ls` or `echo >`.
- **Expand:** replaces `$VAR` and `$?` with their values.
- **Build commands:** groups tokens into commands with their redirections.
- **Execute:** runs built-ins directly. Other commands run in child processes connected by pipes.

Memory is managed with a small garbage collector that frees everything after each command.

## 06 / Installation

**Requirements:** macOS, `cc`, `make`, GNU Readline

```bash
git clone git@github.com:AyoubLafdili/minishell.git
cd minishell
make
```

## 07 / Usage

```bash
./minishell
```

```text
Minishell-1.0$ echo "Hello $USER" | tr a-z A-Z > out.txt
Minishell-1.0$ cat << EOF | wc -l
> line one
> line two
> EOF
Minishell-1.0$ export NAME=42
Minishell-1.0$ echo $NAME
Minishell-1.0$ exit
```

## 08 / Testing

There are no automated tests. The shell was tested by hand against Bash, comparing output, error messages and exit codes.

## 09 / Challenges

- **Quotes inside one word:** `a"$X"'$Y'` mixes three rules in one argument. Each part is kept as its own token and joined later.
- **`Ctrl-C` in a here-doc:** the here-doc runs in a child process, so it can be cancelled without closing the shell.
- **File descriptor leaks:** each child closes every pipe end and file it doesn't use.

## 10 / Resources

- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [GNU Readline](https://tiswww.case.edu/php/chet/readline/rltop.html)

**Book:** [*The Linux Programming Interface*](https://broman.dev/download/The%20Linux%20Programming%20Interface.pdf) by Michael Kerrisk. Chapters used for this project:

| Topic | Chapters |
|:------|:---------|
| File I/O | 4 · The Universal I/O Model, 5 · Further Details (`dup2`) |
| Processes | 24 · Process Creation, 25 · Process Termination, 26 · Monitoring Child Processes, 27 · Program Execution |
| Signals | 20 · Fundamental Concepts, 21 · Signal Handlers |
| Pipes | 44 · Pipes and FIFOs |
| Terminal | 62 · Terminals (`termios`) |

## 11 / Contributors

| Contributor | Contributions | GitHub |
|:------------|:--------------|:-------|
| <img src="https://images.weserv.nl/?url=github.com/AyoubLafdili.png&w=96&h=96&fit=cover&mask=circle" width="32" align="center" alt=""> &nbsp;Ayoub Lafdili | Parsing, here-docs, execution, pipes, redirections | [@AyoubLafdili](https://github.com/AyoubLafdili) |
| <img src="https://images.weserv.nl/?url=github.com/ezahiri10.png&w=96&h=96&fit=cover&mask=circle" width="32" align="center" alt=""> &nbsp;El Mustapha Zahiri | Expansion, built-ins, environment, signals | [@ezahiri10](https://github.com/ezahiri10) |

## 12 / Author

**Ayoub Lafdili** · 1337 Coding School · 42 Network

[@AyoubLafdili](https://github.com/AyoubLafdili)

---

<div align="center">

<sub>minishell · 1337 Coding School · 42 Network</sub>

</div>
