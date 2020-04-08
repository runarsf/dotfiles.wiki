This repository includes a wrapper around git to make management of dotfiles easier, using git bare repositories.\
All git commands will work, as long as `.` is **not** provided as one of the arguments.

Inspiration taken from:\
https://www.atlassian.com/git/tutorials/dotfiles

Not really sure if this is required...\
`echo "dotfiles" > "${HOME}/.gitignore"`

### This goes in your shell's rc file
```bash
dotfiles () {
  for var in "$@"; do
    if test "${var}" = "."; then
      printf "STOP."
      return 1
    fi
  done
  git --git-dir="${HOME}/dotfiles" --work-tree="${HOME}" "$@"
}
```

### Install
```bash
# Clone the dotfiles repository.
git clone --bare git@github.com:runarsf/dotfiles.git "${HOME}/dotfiles"

# Add an alias in this shell scope
alias dotfiles='git --git-dir="${HOME}/dotfiles" --work-tree="${HOME}"'

dotfiles checkout # See next section if this failed.

# Disable untracked files in `git status`
dotfiles config --local status.showUntrackedFiles no
```

If `dotfiles checkout` failed, you can either:\
&nbsp;&nbsp;a) Force a checkout and overwrite all files, recommended on new systems, most likely to succeed.\
&nbsp;&nbsp;b) Take a backup of everything (under **~/.dotfiles-backup-{date-time}**, recommended on already established systems).\
`a`: To force a checkout, run `dotfiles checkout --force`, then continue.\
`b`: To take a backup:
```bash
# Go to home directory, required, as some of these commands operate with relative paths.
cd "${HOME}"

bak_dir="${HOME}/.dotfiles-backup-$(date +'%m%d%y-%H%M%S')"

mkdir -p "${bak_dir}"

# You may or may not have to run these two commands multiple times, depending on how many files will be checked out.
dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} dirname {} | xargs -I{} mkdir -p "${bak_dir}/{}"

dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} mv {} "${bak_dir}/{}"
```

### Setup script (untested)
```bash
git clone --bare git@github.com:runarsf/dotfiles.git "${HOME}/dotfiles"
alias dotfiles='git --git-dir="${HOME}/dotfiles" --work-tree="${HOME}"'
bak_dir="${HOME}/.dotfiles-backup-$(date +'%m%d%y-%H%M%S')"
mkdir -p "${bak_dir}"
dotfiles checkout
if "$?" -eq "0"; then
  printf "Checked out config."
else
  echo "Backing up pre-existing dotfiles."
  dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} dirname {} | xargs -I{} mkdir -p "${bak_dir}/{}"
  dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} mv {} "${bak_dir}/{}"
fi
dotfiles checkout
dotfiles config status.showUntrackedFiles no
```

### Add new file to dotfiles repo
```bash
dotfiles add .vimrc .config/alacritty/alacritty.yml
dotfiles commit -m "Added .vimrc and alacritty.yml"
dotfiles push
```