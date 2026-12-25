# uptools
Scripts for updating packages for homebrew, rust, python, bun, ruby, lua & perl, and for pruning the leaves every package manager collects.
All scripts are macOS & homebrew specific.

## brewup
Update, upgrade and cleanup homebrew packages.

## cargoup
Update the crates installed with `cargo install`. Named for cargo rather than rust because `rustup` is the rust toolchain installer; this script was called `rustup` before, and `install` removes that old copy.

## pipup
Update python3 packages

## nodeup
Update bun's global node packages. npm, which comes with node, is not used: packages are added, updated and removed with bun.

## gemup
Updates rubygems and the gems installed on top of homebrew's ruby. The gems that ship with ruby are left to homebrew. Plugin stubs left behind by gems that are gone, which make every gem command print "Error loading RubyGems plugin", are removed first.

## gemdedup
Removes copies of the gems that ship with ruby that an old `gem update` installed beside them, plus leftovers of failed installs and extensions built for a previous macOS. Run by hand, `-n` only lists.

## luaup
Updates lua rocks. Rocks installed for a previous lua are installed for the current one first.

## perlup
Updates perl packages with cpanminus and cpan-outdated. That includes the modules that ship with perl, when CPAN has a newer release of one. To leave those to homebrew on a machine where they cannot be fetched or built, put `EXCLUDE_CORE=1` in `$XDG_CONFIG_HOME/uptools/perlup.conf`.

## upall
Update homebrew, rust, python, bun, ruby, lua and perl at once.
Runs brewup, cargoup, pipup, nodeup, gemup, luaup and perlup.

## Pruning leaves
The update scripts only ever add packages. Each package manager has a `*prune` script that lists its leaves, the installed packages nothing else depends on, and asks about each one: keep (the default), remove, skip, or show details. Kept names are remembered in `$XDG_CONFIG_HOME/uptools/<group>.keep` and never asked about or removed again; skipped ones are asked about next time. The chosen packages are removed, and the leaves that reveals are removed too when the package manager knows they were only ever installed as dependencies, or asked about otherwise.

Every pruner takes the same flags: `-n` lists the leaves and exits, `-p` reviews the kept names first (unprotect, remove, or drop entries that are no longer installed), `-a` asks about every revealed leaf, `-y` removes every revealed leaf without asking. Packages the update scripts themselves rely on are protected and shown as built-in.

## brewprune
Casks, then formulae. Uses `brew leaves`, `brew autoremove` for the dependencies a removal orphans, and `brew tab --installed-on-request` so that a kept dependency is never autoremoved.

## pipprune
Packages in `~/.venv`. Builds the dependency graph itself so that packages wanted by an installed extra count as needed, and uses pip's record of which packages were asked for to decide which revealed leaves go without asking.

## nodeprune
bun's global packages.

## gemprune
Gems installed on top of homebrew's ruby. The gems that ship with ruby and rubygems-update are left alone.

## luaprune
Lua rocks, those of a previous lua included: they are listed as `name@X.Y` so the old tree can go once luaup has installed them for the current lua.

## perlprune
CPAN distributions installed with cpanminus, graphed from the metadata it writes. Upgraded copies of core modules are left alone.

## cargoprune
Crates installed with `cargo install`. Called `rustprune` before it was renamed to match cargoup; `install` removes that old copy, and the kept names in `cargo.keep` carry over.

## goprune
Binaries in `$GOBIN`.

## pruneall
Runs every pruner, language package managers first and homebrew last. `pruneall -p` then `upall` is the yearly audit.

## install
Install homebrew versions of bash, rust, python, node, bun, ruby, lua, perl and go as well as tools for updating rust, python and perl. bash because the scripts need version 4 or later and macOS ships 3.2: they run with the first `bash` on `PATH`, so homebrew's has to come before `/bin` there.

node is installed only as a runtime: a command added with `bun add -g` whose script starts `#!/usr/bin/env node`, as most do, needs a `node` on `PATH` to run. The scripts never use npm, and run their own JavaScript with bun.

Sets up the three userland environments the scripts work on when they are missing, and leaves them alone otherwise:

- python: a venv at `~/.venv`, with its commands in `~/.venv/bin`.
- bun: its global project at `~/.bun/install/global` (`$BUN_INSTALL/install/global`), which holds the `package.json`, `bun.lock` and `node_modules` of everything added with `bun add -g`, with their commands linked into `~/.bun/bin`. Not a `package.json` in `~` itself, which every directory below it without one of its own would take for its project.
- go: `~/go/bin` (`$GOBIN`, or `$GOPATH/bin` when that is not set), where `go install` puts its binaries.

None is put on `PATH`: add `~/.venv/bin`, `~/.bun/bin` and `~/go/bin` in your shell's startup files.

Copy or symlink the updater and pruner scripts, which live in `src/`, to /usr/local/bin/, using sudo (which asks for your password) when that directory is missing or not writable by you.
Optionally installs symlinks to this cloned directory's `src/` with -l parameter

```sh
$ ./install -l
$ upall
```
