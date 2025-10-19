# Shell and Command-Line Operations

## 4.1 Shell Expansion and Operators

### Wildcards, brace expansion, tilde expansion
- * - Matches any number of characters
- ? - Matches a single character
- [abc] - Matches any character in brackets
- {1,2,3} - Brace expansion for multiple values
- ~ - Tilde expansion for home directory

### Command substitution, quoting, and escaping
- $(command) - Execute command and substitute output
- `command` - Older syntax for command substitution
- " " - Double quotes preserve literal value except for $, `, \
- ' ' - Single quotes preserve exact literal value
- \ - Escape character to treat next character literally

## 4.2 Control Operators and Pipelines

### Control operators: ;, &&, ||, |
- ; - Execute commands sequentially regardless of success/failure
- && - Execute second command only if first succeeds
- || - Execute second command only if first fails
- | - Pipe output of first command as input to second command

### Input/output redirection (>, >>, <, 2>, &>)
- > - Redirect stdout to file (overwrites)
- >> - Redirect stdout to file (appends)
- < - Redirect file to stdin
- 2> - Redirect stderr to file
- &> - Redirect both stdout and stderr to file

### Filters: grep, cut, awk, sed, sort, uniq
- grep - Search for patterns in text
- cut - Extract specific fields from lines
- awk - Pattern scanning and processing language
- sed - Stream editor for filtering and transforming text
- sort - Sort lines of text
- uniq - Report or omit repeated lines

## 4.3 Shell Variables and History

### Environment variables
- PATH - Directories where executable programs are located
- HOME - User's home directory
- USER - Current user name
- SHELL - Current shell
- export - Make variable available to child processes

### Persistent variables via .bash_profile
- .bash_profile - Executed for login shells
- .bashrc - Executed for interactive non-login shells
- .bash_logout - Executed when login shell exits

### History and command recall
- history - Show command history
- !n - Execute command number n from history
- !! - Execute previous command
- !string - Execute last command starting with string