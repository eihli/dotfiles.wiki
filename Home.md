There is some weird relative link stuff going on.

Directory structure of:
```
/
Home.md
emacs/
  emacs.md
  vim.md
```

And a link in `Home.md` to `./vim`, it would correctly link to `vim.md`. You don't need the full path `./emacs/vim`.
 

With a structure of:
```
/
Home.md
emacs/
  vim.md
```

You cannot link to `vim.md` with either `./emacs/vim` nor `./vim`. It takes you to 404 page not found on some raw github user page.

Apparently, you need to have a `.md` file with the same name as the directory to do any linking inside the directory. And once you do, you don't need the full path name. Not sure how namespacing would work...

Welcome to the dotfiles wiki!

[How to install and configure emacs](./emacs/emacs)


[Vim](./vim)