Inspiration taken from:\
https://www.atlassian.com/git/tutorials/dotfiles

Not really sure if this is required...\
`echo "dotfiles" > "${HOME}/.gitignore"`

### This goes in your shell's rc file```bash
git() {
    if [ "$1" = "add" -o "$1" = "stage" ]; then
        if [ "$2" = "." ]; then
            printf "'git %s .' is currently disabled by your Git wrapper.\n" "$1";
        else
            command git "$@";
        fi
    else
        command git "$@";
    fi;
}
```

### Install
```bash
# Go to home directory, required, as some of these commands operate with relative paths.
cd

# Clone the dotfiles repository.
git clone --bare git@github.com:runarsf/dotfiles.git "${HOME}/dotfiles"

# Add an alias in this shell scope
alias dotfiles='git --git-dir="${HOME}/dotfiles" --work-tree="${HOME}"'

dotfiles checkout # See next section if this failed.

# Disable untracked files in `git status`
dotfiles config --local status.showUntrackedFiles no

# 
dotfiles checkout
```

If `dotfiles checkout` failed, you can either:\
&nbsp;&nbsp;a) Force a checkout and overwrite all files, recommended on new systems.\
&nbsp;&nbsp;b) Take a backup of everything (under **~/.dotfiles-backup-{date-time}**, recommended on already established systems).\
`a`: To force a checkout, run `dotfiles checkout --force`, then continue.\
`b`: To take a backup:
```bash
bak_dir="${HOME}/.dotfiles-backup-$(date +'%m%d%y-%H%M%S')"

mkdir -p "${bak_dir}"

dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} dirname {} | xargs -I{} mkdir -p "${bak_dir}/{}"

dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} mv {} "${bak_dir}/{}"
```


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