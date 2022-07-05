### Current MSA (single line view, Linux)

1. Left, Right, Up, Down - move selection with scroll
   * Ctrl - left/right by page, selection is not changed  
   * Shift - change selection and without scroll (some part of the selection may be hided)
   * Ctrl + Shift - scroll up/down by page, selection is not changed
1. Home, End - scroll to begin/end horizontally, selection is not changed
   * Ctrl - this modifier is ignored
   * Shift - scroll to begin/end vertically, selection is not changed
   * Ctrl + Shift - Ctrl modifier is ignored
1. PgUp, PgDown - just scroll by page left/right
   * Ctrl - this modifier is ignored
   * Shift - just scroll by page up/down
   * Ctrl + Shift - Ctrl modifier is ignored
1. Delete - delete selection
   * Ctrl - this modifier is ignored
   * Shift - open dialog
   * Ctrl + Shift - disabled
1. Backspace - delete gaps preceding selection, but not more than selection width  
   * Ctrl - delete gaps preceding selection with width 1
1. Space - insert gaps before selection, gaps width is selection width  
   * Ctrl - insert gaps width 1 before selection
   * Shift - insert gaps before selection, gaps width is selection width, selection changed to inserted gaps
   * Ctrl + Shift - insert gaps width 1 before selection (Shift is ignored)
1. Insert - insert gaps before selection, gaps width is selection width 
   * Ctrl - insert gaps width 1 before selection 
   * Shift - clipboard paste
   * Ctrl + Shift - clipboard paste (Ctrl is ignored)
1. Escape - clear selection

Notes:  
* If click overview, namelist and so on (change focus) then the other shortcuts (if any) will work in these sub-widgets
* There are no shortcuts to switch between these MSA's sub-widgets, only mouse, so selection will be changed
* The shortcuts is not alike as in general text editor, where we have:  
  * Home, End - go to begin/end line, selection is changed
      * Ctrl - goto first/latest position, selection is changed
  * PgUp, PgDown - the same by page
      * Ctrl - different in different editors, selection may be changed
  * Shift - selection is expanded during navigation
  * Ctrl + Shift - selection is expanded during navigation
* On Windows some keys combination work different vs. Linux

### Multiline mode

We have two choices:
1. I suggest to add transparent vertical moving of the selection, i.e. enable moving selection from line to line vertically
1. Don't change selection moving, but anyway add vertical scrolling by the keyboard

### Some suggestions

We have some different choices for the next development
1. Don't change anything
1. Make keyboard shortcuts like in the popular texteditors (Word, Notepad++, ...)
1. Investigate other popular MSA applications and make the same keyboard shortcuts behavior  
1. Ask users what they wants

