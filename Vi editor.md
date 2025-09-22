On red hat there are two alternatives: `vim-minimal` and `vi-enhanced`

If **vim-enhanced** is installed, then a shell alias is set so that if regular users run the vi command, then they automatically get the vim command instead. This alias does not apply to the root user and to other users with UIDs below 200 (which system services use).

If **vim-enhanced** is installed and a regular user wants to use the vi command, then they might have to use the `\vi` command to override the alias temporarily. You can use `\vi --version` and `vim --version` to compare the feature sets of the two commands.

### Vim Operating Modes

![[Pasted image 20250914192553.png]]

**Command Mode**: Also called normal mode, the default mode when a file is opened, used for navigation and manipulation, but not for typing text directly. You use single or multi-character commands to move the cursor, delete, copy (yank), paste (put), or execute other powerful actions. Press `Esc` to return to this mode from any other mode.

**Extended Command Mode**: Allows to execute commands, you enter it by typing a colon (`:`) from Normal Mode, which opens a prompt at the bottom of the screen. Commands in this mode are used for tasks like saving (`:w`), quitting (`:q`), and search and replace (`:s`).

**Insert Mode**: This mode lets you **insert text** into the file, much like a regular text editor. You enter this mode by typing commands like `i` (insert before the cursor), `a` (append after the cursor), or `o` (open a new line below).

**Visual Mode**: This mode is for selecting text. Once a block of text is selected, you can perform actions on it, such as deleting, yanking, or changing its case. There are three sub-modes: character-wise (`v`), line-wise (`V`), and block-wise (`Ctrl` + `v`).

**Replace Mode**: This mode allows you to overwrite existing text as you type. It works like Insert Mode, but instead of pushing text to the right, it replaces the characters under the cursor. To enter Replace Mode, type `R` from Normal Mode.