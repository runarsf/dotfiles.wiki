https://www.atlassian.com/git/tutorials/dotfiles

echo "dotfiles" >> .gitignore

```bash
cd

git clone --bare git@github.com:runarsf/dotfiles.git "${HOME}/dotfiles"

alias dotfiles='git --git-dir="${HOME}/dotfiles" --work-tree="${HOME}"'

dotfiles checkout # See next section if this failed.

dotfiles config --local status.showUntrackedFiles no

dotfiles checkout
```

If `dotfiles checkout` failed, you can either force a checkout (overwrite all files, recommended on new systems), or take a backup of everything (under **~/.dotfiles-backup-{date-time}**, recommended on already established systems).
To force a checkout, run: `dotfiles checkout --force`, then continue.
To take a backup 
```bash
bak_dir="${HOME}/.dotfiles-backup-$(date +'%m%d%y-%H%M%S')"

mkdir -p "${bak_dir}"

dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} dirname {} | xargs -I{} mkdir -p "${bak_dir}/{}"

dotfiles checkout 2>&1 | grep -E -e "^\s+.*$" | awk {'print $1'} | xargs -I{} mv {} "${bak_dir}/{}"
```