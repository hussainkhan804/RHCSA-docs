# 4.2 Control Operators and Pipelines

## Control operators: ;, &&, ||, |
- ; - Execute commands sequentially regardless of success/failure
- && - Execute second command only if first succeeds
- || - Execute second command only if first fails
- | - Pipe output of first command as input to second command

## Input/output redirection (>, >>, <, 2>, &>)
- > - Redirect stdout to file (overwrites)
- >> - Redirect stdout to file (appends)
- < - Redirect file to stdin
- 2> - Redirect stderr to file
- &> - Redirect both stdout and stderr to file

## Filters: grep, cut, awk, sed, sort, uniq
- grep - Search for patterns in text
- cut - Extract specific fields from lines
- awk - Pattern scanning and processing language
- sed - Stream editor for filtering and transforming text
- sort - Sort lines of text
- uniq - Report or omit repeated lines