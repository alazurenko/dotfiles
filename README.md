# dotfiles

Personal macOS configuration and development environment setup.

## Setup

```bash
./run          # Install packages and run one-off setup (brew first)
./run --dry    # Preview what would be executed
./run <filter> # Run only scripts whose path contains the filter
./dot apply    # Copy configs into $HOME
```

## Configs

`home/` mirrors `$HOME`. Files are copied, not linked, and live edits are never
overwritten unless you name the file. Paths are relative to `$HOME`.

```bash
./dot status       # What differs
./dot diff [path]  # How it differs
./dot apply        # Install new and updated files, skip files edited live
./dot apply <path> # Repo wins; the live file is backed up first
./dot pull <path>  # Live wins; review with git diff before committing
./dot help         # Commands, states and examples
```

- To manage a new file, add it under `home/`.
- Deleting a file from `home/` does not delete the live copy.
- `dot` records what it last installed in `~/.local/state/dotfiles`.

## Local files

These stay out of the repo:

- `~/.gitconfig.local`: machine-specific git settings, such as extra `includeIf` blocks
- `~/.gitconfig-work.local`: work email
- `~/.config/fish/secrets.fish`, `~/.config/workspaces.toml`: created from
  examples in `config/` by `./run`

Import the Karabiner rules from Karabiner-Elements -> Complex Modifications.
Reference values are in `config/karabiner-elements/parameters.txt`.
