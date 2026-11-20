# Search and replace

```
:[range]s/search/replace/g

:8,10 s/thisstring/thatstring/g
```

To do whole file: `%s/thisstring/thatstring/g`


# Copy/Paste

1. Position the cursor where you want to begin cutting.
2. Press v to select characters (or uppercase V to select whole lines).
3. Move the cursor to the end of what you want to cut.
4. Press d to cut (or y to copy).
5. Move to where you would like to paste.
6. Press P to paste before the cursor, or p to paste after.

# Delete all lines

```
Esc + gg + dG

can be undone with 'u'
```

# Accidental Ctrl + Z

I accidentally hit Ctrl + z in vim trying to undo something. how do I get back to my session. vim is merely suspended as as background process.

To get back to your Vim session, type `fg` into your terminal and press Enter.

Undo: Press `u` to undo your last action.Redo: Press `Ctrl + R` to redo an action you just broke.

# Swap file recovery - if `fg` fails

Open the file normally again by typing: `vim your_file_name`. Vim will show a warning screen stating that a swap file already exists. 
* Press `r` to recover your unsaved data.
* Once recovered, save the file using `:w`.
* Exit Vim (:q) and delete the old swap file if prompted, or delete it manually so the warning stops appearing.