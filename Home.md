This repository includes a wrapper around git to make management of dotfiles easier, using git bare repositories.\
All git commands will work, as long as `.` is **not** provided as one of the arguments.

### This goes in your shell's rc file
```bash
# If you're using my dirtygit script (https://github.com/runarsf/dotfiles/blob/master/.local/bin/dirtygit)
alias dirtydots='echo GIT_DIR="${HOME}/dotfiles" WORK_TREE="${HOME}" GIT_ADD="-u" dirtygit'
alias dots='dotfiles'
dotfiles () {
  if test "$#" -eq "0"; then
    dotfiles status
    return 0
  fi
  for var in "$@"; do
    if test "${var}" = "."; then
      printf "\'.\' argument disabled by dotfiles git wrapper."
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

If `dotfiles checkout` failed, you can either:
1. Force a checkout and overwrite all files, recommended on new systems, most likely to succeed.\
To force a checkout, run `dotfiles checkout --force`, then continue.
2. Take a backup of everything (under **~/.dotfiles-backup-{date-time}**, recommended on already established systems).\
To take a backup:
    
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
dotfiles config status.showUntrackedFiles no # IMPORTANT!
```

### Add new file to dotfiles repo
```bash
dotfiles add -u # Add unstaged files, alternatively add them individually
dotfiles commit -m "Added .vimrc and alacritty.yml"
# The first time you push from a new machine you will have to run this, if you have pushed before you can simply run `dotfiles push`
dotfiles push --set-upstream origin master
```