# Basic Vim Commands
### Quick Reference 
Command | Description
------- | -------------
`\`     | My `<leader>` Key
`y$`    | Yank to eol
`yt"`   | Yank til quote
`yiwp`  | Yank inner word, paste!
`:80,82co .` | copy line's 80-82 and paste at cursor


### Navigation
Command | Description
------- | -------------
`<ctrl>d`| Down half page
`<ctrl>u`| Up half page
`$`   | End of line
``   |

### Commands
Command | Description
------- | -------------
`:ls`   | List all open files
`:ene`  | Open blank new file
`:on`   | Close all windows except current
`:r <file name>`   | Paste contents of file at cursor
`:so %`   | Loads current buffer vim configuration (reload vimrc)
``   |

### Windows + Tabs
Command | Description
------- | -------------
`<ctrl> hjkl` | Navigate vim splits and tmux panes
`<ctrl>w r`   | Rotate window clockwise
``   |
``   |

### Registers
Command | Description
------- | -------------
`:reg`  | View all current registers
`"ayy`  | Yank to 'a' register
`"ap`   | paste contents of 'a' register
`"Ayy`  | Append yank to 'a' register

### Macros
Command | Description
------- | -------------
`qa`   | Begin recording macro to `a` register
``   |

### Section
Command | Description
------- | -------------
``   |
``   |

----------------
# Plugins
## Autocomplete Plugins
### Vim-Surround
Command | Description
------- | -------------
`cs"'`  | Type within " to change them to ' <br/>
`ysiw""`| Type on a word to surround it with "" <br/>
`yss<div>`| Type on a line to surround it with<br/>

## Search Plugins
### Tagbar - Overview of current file on the right
Command | Description
------- | -------------
`:TagbarToggle`|Show/Hide Tagbar

### Ctrl+P - Fuzzy search,  remap this to use fzf
Command | Description
------- | -------------
`Ctrl+p`| Opens fuzzy search

### Ctags - Indexes function definitions in a folder
Command | Description
------- | -------------
`<leader> + c`  |   Create tags file in current directory
`<leader> + .`  |   Fuzzy search in ctags
`<leader> + ]`  |   Find function definition
`<leader> + [`  |   Return back to function use (up the tree)

### ag - The silver searcher.  Used in vim via Ack!!
Command | Description
------- | -------------
`<leader> + a`|    #fuzzy search in folder

### Easy-motion
Command | Description
------- | -------------
`\\w`  | Displays words below cursor
`\\s<any char>`| Displays instances of that char

### Vim-rspec
Command | Description
------- | -------------
`\t`  | Run current spec file
`\g`  | Run nearest spec (context etc)

### Emmet
Command | Description
------- | -------------
`<Tab>` | Convert highlighted value
Ex: `div>span>a>` | <div>\n<span>\n<a href=""></a>\n</span>\n</div>
