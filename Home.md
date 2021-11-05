This article covers dotfile management using git bare repositories.\
As `dotfiles` is just a wrapper around git, all git commands will work, as long as `.` is **not** provided as one of the arguments (this is to prevent you from accidentally adding your entire home directory).

# Arch + bspwm desktop quickstart

```bash
# Arch
sudo pacman -Syu zsh alacritty bspwm sxhkd rofi base-devel dunst vim neovim polybar tmux yay ueberzug mediainfo trash-cli highlight dnsutils texlive-most biber texlive-bibtexextra arandr xdo python3 python-pip stalonetray playerctl xorg-xsetroot jq krusader kio-extras docker docker-compose autorandr lxrandr lxappearance # ffmpegthumbnailer poppler odt2txt docx2txt picom xorg-xsetroot stalonetray
yay -Syu wmutils-git dragon-drag-and-drop gllock-git ttf-font-awesome-4 lf glow picom-jonaburg-git sharenix-git spotify todotxt sleek betterlockscreen tllocalmgr-git bsp-layout # undistract-me-git bsp-layout
# gpg --keyserver keyserver.ubuntu.com --recv-key <spotify_gpg_key>
mkdir -p ~/data
# set up ssh keys and add to github
ssh-keygen -t rsa -b 4096 -o -a 100 -C "<name>"
git clone git@github.com:runarsf/wallpapers.git ~/data/wallpapers
git clone git@github.com:runarsf/fonts.git ~/.fonts
sudo fc-cache -f
sudo systemctl {stop,disable} lightdm
python3 -m pip install --user --upgrade pynvim
chsh -s /bin/zsh
# install bsp-layout
```

# Clone existing dotfiles

```bash
DOTBARE_REPO="git@github.com:runarsf/dotfiles.git"
DOTBARE_DIR="${HOME:-~}/.config/dotfiles/.git"
DOTBARE_TREE="${HOME:-~}"

# Create parent directories of DOT_DIR
mkdir -p "$(dirname "${DOTBARE_DIR:?}")" "$(dirname "${DOTBARE_TREE:?}")"

# Clone repo
git clone --bare "${DOTBARE_REPO:?}" "${DOTBARE_DIR:?}"

# Set up temporary alias
alias dotfiles='git --git-dir="${DOTBARE_DIR}" --work-tree="${DOTBARE_TREE}"'

# Only show tracked files in version control
dotfiles config --local status.showUntrackedFiles no
dotfiles config --local user.name "Runar Fredagsvik"
dotfiles config --local user.email "runarsf@protonmail.com"
dotfiles config --local pull.rebase false

# Checkout your dotfiles
# NB! If this failed, you simply have to do as git tells you to. Either delete or move the conflicting files.
# If you're on a new system you can most likely delete them without any issues.
# Continue reading for more info.
dotfiles checkout
```

> `error: The following untracked working tree files would be overwritten by checkout:`
If `dotfiles checkout` failed with the above error you can either:
&nbsp;&nbsp;a) Force a checkout (`dotfiles checkout --force`) and overwrite all files (recommended on *new* systems).
&nbsp;&nbsp;b) Take a backup of the files listed in the error (recommended on already established systems).
{.is-danger}

### Taking a backup{.tabset}

#### Manually

If the error doesn't list too many files, you can simply move all the files to somewhere else to avoid the conflict
I would personally avoid this method if possible, as it can get messy if you have a lot of conflicting files.
Example:

```bash
$ dotfiles checkout
error: The following untracked working tree files would be overwritten by checkout:
	.profile
Please move or remove them before you switch branches.
Aborting

$ rm -f .profile

# OR

$ mv .profile .profile.bak

# OR

$ mkdir -p "${HOME}/.dotfiles-backup"
$ mv .profile ~/.dotfiles-backup
```

#### Automatically
```bash
cd "${HOME}"
bak_dir="${HOME}/.dotfiles-backup-$(date +'%m%d%y-%H%M%S')"
mkdir -p "${bak_dir}"

# You may or may not have to run these two commands multiple times, depending on how many files will be checked out.
dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} dirname {} | xargs -I{} mkdir -p "${bak_dir}/{}"
dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} mv {} "${bak_dir}/{}"
```

# Getting started

## This goes in your shell's rc file
This will act as a wrapper around git to easily manage your dotfiles.
See updated version in [my zshrc](https://github.com/runarsf/dotfiles/blob/master/.config/zsh/.zshrc).
```bash
export DOT_DIR="${HOME}/.config/dotfiles/.git"
export DOT_TREE="${HOME}"

# Easily check if something is added to dotfiles with `dotted <file>`
alias dotted='dotfiles ls-files --error-unmatch'
# https://github.com/runarsf/dotfiles/blob/master/.local/bin/dirtygit
# `dirtydots -yy`
alias dirtydots="dirtygit --git-dir '${DOT_DIR}' --work-tree '${DOT_TREE}' --git-add '-u'"
alias dots='dotfiles'
dotfiles () {
  if test "${#}" -eq "0"; then
    dotfiles status
    return 0
  fi
  for var in "${@}"; do
    if test "${var}" = "."; then
      printf "\'.\' argument disabled by dotfiles git wrapper."
      return 1
    fi
  done
  git --git-dir="${DOT_DIR}" --work-tree="${DOT_TREE}" "${@}"
}
```

### Setup script (untested)

```bash
git clone --bare git@github.com:runarsf/dotfiles.git "${HOME}/dotfiles"
alias dotfiles='git --git-dir="${HOME}/dotfiles" --work-tree="${HOME}"'
bak_dir="${HOME}/.dotfiles-backup-$(date +'%m%d%y-%H%M%S')"
mkdir -p "${bak_dir}"
dotfiles config status.showUntrackedFiles no
dotfiles checkout
while true; do
if "$?" -eq "0"; then
  printf "Checked out config ...\n"
else
  printf "Backing up pre-existing dotfiles ...\n"
  dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} dirname {} | xargs -I{} mkdir -p "${bak_dir}/{}"
  dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} mv {} "${bak_dir}/{}"
fi
dotfiles checkout
```

### Add new file to dotfiles

```bash
dotfiles add <file>
dotfiles add -u # Add unstaged files, alternatively add them individually
dotfiles commit -m "Added .vimrc and alacritty.yml"
# The first time you push from a new machine you will have to run this, if you have pushed before you can simply run `dotfiles push`
dotfiles push --set-upstream origin master
```