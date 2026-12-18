# Dotfiles (OpenMandriva)

Shell, terminal and app configuration, organized as GNU Stow packages for
deployment across fresh OpenMandriva installations.

> **The desktop environment moved out.** AwesomeWM + Quickshell — the bar,
> notifications, Settings app, power menu, locking, theming — now live in
> their own repo:
> **[awesome-quickshell-de](https://github.com/schappellshow/awesome-quickshell-de)**.
> Install it from there; the two repos are independent and neither links to
> the other.

## Quick start (fresh machine)

```bash
git clone git@github.com:schappellshow/stow.git ~/stow   # or https
cd ~/stow && ./install-dotfiles.sh
```

`install-dotfiles.sh` installs the apps these configs are for (dnf), stows
`app-configs local pictures`, and enables the backup timer. It's
idempotent — re-run it after every pull.

## Stow packages

```
~/stow/
├── app-configs/     # ~/.config — kitty, ghostty, micro, espanso, fastfetch
├── local/           # ~/.local — budget, update.sh, .desktop entries
├── pictures/        # ~/Pictures — wallpapers, OM logos
├── shell/           # .bashrc, .zshrc, .bash_profile
├── zsh/             # Oh-My-Zsh customizations
├── conky/           # Conky widget themes (+ conky-startup.sh)
└── sddm-theme/      # SDDM Sugar Candy login theme (system-level, sudo)
```

`install-dotfiles.sh` stows `app-configs local pictures`. The rest are
opt-in:

```bash
cd ~/stow
stow shell zsh conky            # user-level extras
sudo stow -t / sddm-theme       # login theme, then set Current=sugar-candy
                                # in /etc/sddm.conf [Theme]
```

The `conky` package is also what the desktop repo's `Super+Shift+M` system
monitor pops out — that feature reads whatever conkyrc path you set in its
Settings app, so it's optional and requires no coupling between the repos.

## Managing packages

```bash
stow <package>       # install (symlink into $HOME)
stow -R <package>    # restow after changes
stow -D <package>    # remove
stow --simulate --verbose <package>   # dry run
```

Everything is symlinked, so edits in the repo are live immediately.

## Budget upload command

The `local` package includes `budget`, which uploads
`~/Documents/Budget_2026.xlsx` to `/my-files/Budget_2026.xlsx` in Proton Drive.
It updates the existing file as a new revision, preserving previous revisions.
Identical content is skipped. Save the workbook before running the command.

On another machine:

1. Install the Proton Drive CLI that provides the `proton-drive` command
   (with `filesystem upload --file-conflict-strategy create-new-revision`
   support), and make sure it is on `PATH`.
2. Authenticate on that machine with `proton-drive auth login`.
3. Pull this repository and deploy the script:

   ```bash
   git -C ~/stow pull
   stow --dir="$HOME/stow" --target="$HOME" -R local
   ```

4. Ensure `~/.local/bin` is on `PATH` and the workbook exists at
   `~/Documents/Budget_2026.xlsx`, then run `budget`.

If Stow reports a conflict with an existing `~/.local/bin/budget`, move that
file aside first and repeat the Stow command. The workbook and Proton
credentials are not included in this repository.

## Notes

- `docs/laptop-credentials-runbook.md` covers the laptop's
  Mailspring/SSH credential prompts.
- Backups moved to the desktop environment repo, where they are a setting
  rather than a dotfile: Settings → Backups in
  [awesome-quickshell-de](https://github.com/schappellshow/awesome-quickshell-de).
  They are off until you turn them on, and a machine with no backup disk
  says so on that page instead of raising a notification at every login.
