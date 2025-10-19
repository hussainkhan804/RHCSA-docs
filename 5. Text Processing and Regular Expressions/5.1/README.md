# 5.1 Basic Regular Expressions

## Character sets, quantifiers, anchors
- [abc] - Match any character in the set
- [^abc] - Match any character not in the set
- . - Match any single character except newline
- ^ - Match beginning of line
- $ - Match end of line
- * - Match zero or more of preceding character
- + - Match one or more of preceding character
- ? - Match zero or one of preceding character
- {n,m} - Match between n and m occurrences

## Tools: grep, egrep, sed
- grep - Standard regular expression matching
- egrep - Extended regular expressions (equivalent to grep -E)
- sed - Stream editor with regular expression support