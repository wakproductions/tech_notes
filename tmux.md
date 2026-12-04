3 layers of terminal - sessions windows panes

every keyboard shortcut starts with a prefix: `Ctrl+B, then the command key`

```
# start new session
tmux new -s name

tmux ls

#attach session
tmux a -t <name>

tmux kill-session -t <name>

# Detach
Ctrl+B,D

# !!! careful Ctrl+D without the B first deletes the session!


# Show interactive list of sessions for easy switch
`Ctrl+B,S
```

# Windows listed in the green status bar
• Ctrl + b then c. Create a new window.
• Ctrl + b then ,. Rename the current window.
• Ctrl + b then n / p. Move to the next or previous window.
• Ctrl + b then 0-9. Jump directly to a window by its number.
• Ctrl + b then w. Open an interactive tree to preview and jump across all windows and sessions.
• Ctrl + b then &. Kill the current window (or type exit in the shell).


# Panes (split screens)
• Ctrl + b then %. Split the pane vertically (left and right).
• Ctrl + b then ". Split the pane horizontally (top and bottom).
• Ctrl + b then <Arrow Key>. Move focus to the pane in that direction.
• Ctrl + b then z. Zoom the active pane to full screen; press again to unzoom.
• Ctrl + b then x. Close the current pane (or type exit / Ctrl + d).
• Ctrl + b then Ctrl + <Arrow Key>. Resize the current pane (hold Ctrl while pressing the arrow).


# Scrolling
`Ctrl+B,[` - copy mode to scroll up/down using arrow keys, pgup/pgdown, vim keys (gg, G), q exits
`Ctrl+B,?` - show active key bindings

# Logging
`Ctrl+B,:`, then `pipe-pane -o 'cat >> ~/tmux-#S-#W.log'`