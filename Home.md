# 📦 dotfiles

This page covers setup and usage of dotfile management using git bare repositories in a linux environment.\
In short, a git bare repository is no different from a normal git repository, other than that the .git directory can be located somewhere else. In my setup, I prefer to keep the .git folder in *~/.config/dotfiles/.git* to keep my home directory uncluttered. \
The `dotfiles` command (and its derivatives) is just a wrapper around git that makes using git bare repositories a lot less painful.


## 🚀 Quickstart

These short instructions assume you've already set up a repository to use for your dotfiles, as mentioned in [🍱 Setting up from scratch](#-setting-up-from-scratch).\
It also includes a few optional steps I generally use when setting up a new system.

1. Install packages<sup>[[1](#packages)]</sup>

2. Set up ssh key and add to [GitHub](https://github.com/settings/tokens) —

    ```bash
    ssh-keygen -t ssh-ed25519 -b 4096 -o -a 100 -C "runarsf"
    ```

3. Set up dependencies —

    ```bash
    mkdir -p ~/data
    git clone git@github.com:runarsf/wallpapers.git ~/data/wallpapers
    git clone git@github.com:runarsf/fonts.git ~/.local/share/fonts
    fc-cache -vf
    python3 -m pip install --user --upgrade pynvim

    git clone git@github.com:runarsf/screenshot.git ~/data/screenshot
    cd ~/data/screenshot
    sudo make install

    sudo pacman -Syu
    sudo pacman -S git xorg-server xorg-apps xorg-xinit xorg-xmessage libx11 libxft libxinerama libxrandr libxss pkgconf trayer-srg dmenu

    # Import/create GPG key for pass
    #   Export public key: gpg --output public.pgp --armor --export root@runarsf.dev
    #   Generate: gpg --full-generate-key
    #   Export secret key: gpg --output backupkeys.pgp --armor --export-secret-keys --export-options export-backup root@runarsf.dev
    #   List keys: gpg --list-secret-keys --keyid-format=long
    #   Import (sec): gpg --allow-secret-key-import --import sec.gpg
    #   Import (pub): gpg --import pub.gpg
    #   Trust: gpg --edit-key <key_id>; trust; 5; quit
    gpg --list-keys
    pass init <key_id>
    pass insert Screenshot/XBB_TOKEN
    ```

4. Disable display manager —

    In my configuration, starting X is handled by `startx`, which is automatically run when you're logging in on TTY1, see [.xinitrc](https://github.com/runarsf/dotfiles/blob/master/.xinitrc).\
    Note that if you run `xfce4-powermanager`, `xfce4-screensaver` will still magically show up for some questionable reason to greet you with a lockscreen when you're idle.

    ```bash
    sudo systemctl {stop,disable} {lightdm,gdm,sddm}
    ```

5. Set the default shell —

    ```bash
    chsh -s /bin/zsh
    ```


## 🍱 Setting up from existing repo

1. Set environment variables and alias —

    *You should make this section persistent (except `${DOTFILES_REPO}`), by exporting them from your shell's configuration file (e.g. [~/.zshrc](https://github.com/runarsf/dotfiles/blob/master/.config/zsh/.zshrc)).*\
    Enter the following commands in a terminal:

    ```bash
    DOTFILES_REPO="git@github.com:runarsf/dotfiles.git"
    DOTFILES_TREE="${HOME:-~}"
    DOTFILES_DIR="${XDG_CONFIG_HOME:-${HOME:-~}/.config}/dotfiles/.git"
    alias dotfiles='git --git-dir="${DOTFILES_DIR:?}" --work-tree="${DOTFILES_TREE:?}"'
    ```

2. Ensure the git-bare and tree directories exist: `mkdir -p "$(dirname "${DOTFILES_DIR:?}")" "$(dirname "${DOTFILES_TREE:?}")"`

3. Clone the repository —

    ```bash
    git clone --bare "${DOTFILES_REPO:?}" "${DOTFILES_DIR:?}"
    ```
    
    If the remote (`${DOTFILES_REPO}`) is already configured (non-empty), you should run `dotfiles checkout` after cloning.
    If you have local files that are conflicting with the remote files, you should remove all local files and run `dotfiles checkout` again. Alternatively, if you just want to overwrite all local files with the remote files, you can run `dotfiles checkout --force` (only recommended on newly installed systems).
    
    ```bash
    $ dotfiles checkout
    error: The following untracked working tree files would be overwritten by checkout:
      .profile
      .xinitrc

    $ rm -f .profile .xinitrc
    $ dotfiles checkout
    ```

4. Configuring the local repository —

    ```bash
    dotfiles config --local status.showUntrackedFiles no
    dotfiles config --local core.hooksPath "${XDG_CONFIG_HOME:-${HOME:-~}/.config}/dotfiles/hooks"
    dotfiles config --local user.name "Runar Fredagsvik"
    dotfiles config --local user.email "root@runarsf.dev"
    dotfiles config --local pull.rebase false

    dotfiles submodule update --init --recursive

    cd "${XDG_CONFIG_HOME:-${HOME:-~}/.config}/xmonad"
    stack install
    xmonad --recompile

    startx
    ```

5. Now you can begin conveniently ricing your system —

    **A couple things to note:**
    - For your own sanity's sake, **don't** run `dotfiles add .`.
        While you only see changes you've made to the already added files (ref. `status.showUntrackedFiles`), attempting to add `.` will still let you add everything in your current directory — so *~ don't ~*.
    - All files you want to add to the repo have to be in the `${DOTFILES_TREE}` directory (recursively).

    **Useful commands:**
    - Add a new/changed file: `dotfiles add .config/bspwm/bspwmrc`
    - Add all changes: `dotfiles add -u`
    - Stage changes: `dotfiles commit -m "Added bspwmrc"`
    - Push changes: `dotfiles push`
        The first time pushing changes you have to run `dotfiles push --set-upstream origin main`.


## 🧰 Other stuff and things

- To add semi-automatic change commits —

    1. Download [dirtygit](https://github.com/runarsf/dotfiles/blob/master/.local/bin/dirtygit) to a directory in your $PATH.
    
    2. Add this alias to your shell's configuration file (e.g. [~/.zshrc](https://github.com/runarsf/dotfiles/blob/master/.config/zsh/.zshrc)): `alias dirtydots="dirtygit --git-dir '${DOTFILES_DIR}' --work-tree '${DOTFILES_TREE}' --git-add '-u'"`.

- I replaced the `dotfiles` alias with a function that runs `dotfiles status` when no arguments are provided —

    ```bash
    dotfiles () {
      if test "${#}" -eq "0"; then
        set -- status
      fi
      git --git-dir="${DOTFILES_DIR}" --work-tree="${DOTFILES_TREE}" "${@}"
    }
    ```

- Sometimes I want to check whether a file is added to the docker-outline repo or not —
    This can be done with an alias: `alias dotted='dotfiles ls-files --error-unmatch'`,
    which works by passing in a file to check: `dotted .config/bspwm/bspwmrc`.
    If it prints the file's name it means the file is already added, and if you see a pathspec error it hasn't been added yet.

- I have also aliased `dots` to `dotfiles` out of convenience, you can see all my dotfiles-related aliases in my [.zshrc](https://github.com/runarsf/dotfiles/blob/master/.config/zsh/.zshrc).


<br><hr>
[<a name="packages" href="#packages">1</a>] Packages:\
&nbsp;&nbsp;&nbsp;&nbsp;`sudo pacman -Syu; sudo pacman -S paru zsh alacritty bspwm sxhkd rofi base-devel pass dunst vim neovim polybar tmux ueberzug trash-cli highlight dnsutils acpi autorandr arandr lxrandr lxappearance python3 python-pip playerctl jq docker docker-compose xorg-xsetroot xdo xdotool xorg-xbacklight xprintidle xclip numlockx wmctrl network-manager-applet trayer-srg starship ripgrep zoxide # mediainfo texlive-most biber texlive-bibtexextra`\
&nbsp;&nbsp;&nbsp;&nbsp;`paru -Syu; paru -S wmutils-git dragon-drop ttf-font-awesome-4 lf picom-jonaburg-git spotify betterlockscreen bsp-layout eww-git # tllocalmgr-git glow colorgrab ttf-font-awesome-4`\
&nbsp;&nbsp;&nbsp;&nbsp;`python -m pip install 'xonsh[full]'`
