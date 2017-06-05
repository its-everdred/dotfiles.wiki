# Basic Vim Commands
### Quick Reference

Command | Description
------- | -------------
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
`:TagbarToggle`

### Ctrl+P - Fuzzy search,  remap this to use fzf
`Ctrl+p`

### Ctags - Indexes function definitions in a folder
`\<leader> + ct`    #(Didnt create this yet) create tags file in current directory

`\<leader> + .`     #fuzzy search in ctags

### ag - The silver searcher.  Used in vim via Ack!!
`\<leader> + a`    #fuzzy search in folder

### Easy-motion
`\\\w`                      -  displays words below cursor

`\\\s<any char>`     -  displays instances of that char



