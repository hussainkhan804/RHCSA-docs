# Editors and File Utilities

## vi and vim editor basics

### Insert, command, and visual modes
- Insert mode (i, a, o) - For entering text
- Command mode (Esc) - For executing commands
- Visual mode (v, V, Ctrl+v) - For selecting text

### Saving, quitting, and search/replace in vi
- :w - Save file
- :q - Quit editor
- :wq or :x - Save and quit
- :q! - Quit without saving
- /pattern - Search forward for pattern
- ?pattern - Search backward for pattern
- :s/old/new - Replace first occurrence in line
- :%s/old/new/g - Replace all occurrences in file
- :%s/old/new/gc - Replace all occurrences with confirmation

### Common vi/vim commands
- h, j, k, l - Move cursor (left, down, up, right)
- dd - Delete current line
- yy - Copy current line
- p - Paste after cursor
- P - Paste before cursor
- u - Undo
- Ctrl+r - Redo
- G - Go to end of file
- gg - Go to beginning of file
- :number - Go to specific line number