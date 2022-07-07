1. Install [fish][fish] and make it the default shell.
1. Make a bare clone of this repository:

    ```sh
    git clone --bare git@github.com:leonsenft/dotfiles.git $HOME/.dotfiles
    ```

1. Checkout the source into `$HOME`:

    ```sh
    git --git-dir=$HOME/.dotfiles --work-tree=$HOME checkout
    ```

1. Hide untracked files:

   ```sh
   dot config --local status.showUntrackedFiles no
   ```

1. Install [vim-plug][vim-plug]:

    ```sh
    curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
      https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
    ```

1. Open `vim` and run `:PlugInstall` to install plugins.
1. Install [tpm][tpm]:

    ```sh
    git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
    ```

1. Open a `tmux` session and press `prefix` + <kbd>I</kbd> to install plugins.

[fish]: https://fishshell.com/
[tpm]: https://github.com/tmux-plugins/tpm
[vim-plug]: https://github.com/junegunn/vim-plug
