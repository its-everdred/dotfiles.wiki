# Basic Vim Commands
### Quick Reference

Command | Description
------- | -------------
\\| My `\<leader>` Key
`y$`    | Yank to eol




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
`\<leader> + ct`|   (Didnt create this yet) Create tags file in current directory
`\<leader> + .`|    Fuzzy search in ctags

### ag - The silver searcher.  Used in vim via Ack!!
Command | Description
------- | -------------
`\<leader> + a`|    #fuzzy search in folder

### Easy-motion
Command | Description
------- | -------------
`\\\w`  | Displays words below cursor
`\\\s<any char>`| Displays instances of that char



