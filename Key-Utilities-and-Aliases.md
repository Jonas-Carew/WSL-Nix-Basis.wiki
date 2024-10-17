# Important Utilities and Aliases to get started

## Aliases for basic navigation

### The Small Things

These are a couple of commands and aliases to speed up navigation of your CLI

- `c` - an alias for `clear`, it clears the screen

- `cl` - runs `clear` and `ls` to clear the screen and print the files in your directory

- `ls` - this is now powered by eza, and has fancy colors and symbols

- `la` - as simple as `ls -a`, it also displays hidden files

- `lz` - lists all files in the directory plus details such as size and git status

- `x` - short for `exit`, it can help you leave shells or quit your terminal

### Desk

Whenever you open WSL, you will still be in the same directory, and navigating out can be a pain. The `desk` function will instantly navigate you to your home directory, clear the screen, and run diyfetch - which displays lots of info about your current session!

You can also run diyfetch at anytime in any place by running the function `fetch`.

### Config

This is actually 3 aliases for whenever you want your own packages. You can use `config` to access your `home.nix` file and change your configuration, `condir` to access the config's directory, so that you can change other bit and pieces of your config, and `rebuild`, a much faster way to type the very long command

```
sudo nixos-rebuild switch --flake /etc/nixos/WSL-Nix-Basis#wsl
```

## Features to use immediately

There are a couple tools that are replacements for your defaults that revolutionize the way you navigate your CLI. These include a replacement for `cd` and `ls` as well as the text editor Neovim and Tmux - a terminal multiplexer.

### Zoxide

Zoxide is a replacement for the `cd` command that uses fuzzy finding to figure out where you wanna go. Run Zoxide with the command `z`, such as

```
z /etc/nixos
```

and now that the path is stored you only need to run `z nixos` and Zoxide will know where to take you!

### Eza

Eza has many cool features and display styles, but the best (in my opinion) features have been packaged into `ls`, `la`, and `lz`, which are covered above.

### Tmux

Tmux is a terminal multiplexer which allows your terminal to run in the background. Start a session simply by running `tmux`, and if anything happens - like your terminal crashing - you can run `tmux a` to attach back to your still running session.

Additionally, pressing your prefix key-combo - <kbd>ctrl</kbd> + <kbd>a</kbd> - allows you to do a lot of other things. 

- <kbd>\<prefix></kbd> + <kbd>c</kbd>  creates a new window and <kbd>\<prefix></kbd> + <kbd>n</kbd>/<kbd>p</kbd>  can navigate you to the *next* and *previous* windows.

- <kbd>\<prefix></kbd> + <kbd>|</kbd>  and <kbd>\<prefix></kbd> + <kbd>-</kbd>  can split your current window into multiple panes. <kbd>\<prefix></kbd> + <kbd>←</kbd>/<kbd>→</kbd>/<kbd>↑</kbd>/<kbd>↓</kbd> will let you change between panes.

and so much more that you can find online!

### Neovim

Neovim is the next level of Vim! Run it with `nvim` to experience Neovim in all its glory! I actually only have an average amount setup here, there is so much more to do, but I would highly recommend learning Vim motions. I go over (in my opinion) the most useful ones for beginners on the [Using Neovim](Using-Neovim) page.

### Git and GitHub

Git and GitHub are two tools that work in amazing unison. For those who are unaware, Git is a version control system, and GitHub allows you to host your Git repositories online. There are several functions that I use to speed up the process of using Git and GitHub, but they also function as expected. Visit the [GitHub Setup]() page on the wiki to set your username and email, as well as setup your SSH keys. This page only has the functions:

- `ga "<your message>"` - this runs `git add -A`, adding all files to the staging area, and then instantly commits them with `git commit -m "<your message>"`. This allows for quick small commits with brief commit messages.

- `gp` - It's as simple as `git push`, I'm just that lazy.

- `gf` - `git commit --amend` - for when you realize you misspelled something half a second after committing.

## Things You Might Not Know

### Soft-Serve

A tool by the wonderful people at [Charm](https://charm.sh/), running `soft` at the root of your git repository (the place with your `.git` file) allows you to see a bunch of nifty details.

### Cloc

Count-Lines-of-Code is an amazing utility, run `cloc .` to see how much code is in any given directory (and subdirectories)!