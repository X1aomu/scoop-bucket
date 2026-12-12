# scoop-bucket

Personal [Scoop](https://scoop.sh) bucket for customized and personal Windows application manifests.

## Usage

```powershell
scoop bucket add x1aomu https://github.com/X1aomu/scoop-bucket
```

Then run `scoop install x1aomu/<manifest>`.

## Manifests

### `git-nossh-nogpg`

Customized manifest based on `main/git` (PortableGit for Windows) with two changes:

- Omits the bundled GnuPG / `pinentry` shims (`gpg`, `gpg-agent`, `gpgconf`, `gpg-connect-agent`, `pinentry`) from `bin`.
- Removes bundled OpenSSH and GnuPG executables (and `usr/lib/{ssh,gnupg}`) during `pre_install`, while keeping shared `msys-*.dll` libraries untouched.

This prevents Git for Windows from shadowing external OpenSSH (e.g. Win32-OpenSSH) and GnuPG (e.g. Gpg4win) both in Windows `PATH` and in Git's internal `PATH` / Git Bash.

#### Switching from `main/git`

```powershell
scoop install x1aomu/git-nossh-nogpg
scoop uninstall git
scoop reset git-nossh-nogpg
```

`scoop reset` restores `GIT_INSTALL_ROOT` and Start Menu shortcuts, which `scoop uninstall git` removes unconditionally.

> [!NOTE]
> The install path becomes `~/scoop/apps/git-nossh-nogpg/current`. Update any direct path references such as `CLAUDE_CODE_GIT_BASH_PATH`.

### `npiperelay`

Maintained [albertony/npiperelay](https://github.com/albertony/npiperelay) fork (replaces `extras/npiperelay`, which tracks `jstarks/npiperelay` `0.1.0`).

```powershell
scoop install x1aomu/npiperelay
```
