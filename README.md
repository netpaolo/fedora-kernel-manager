# Fedora Kernel Manager

`kernel-manager` is a script for **Fedora** systems with an **NVIDIA** card and the
**RPM Fusion** driver (`akmod-nvidia`). It checks whether a new kernel is available and,
before upgrading, verifies that the NVIDIA driver **actually builds** against that kernel.
If it does, the script can upgrade kernel and driver in one go and lock the new version
with `dnf versionlock`.

## Why

RPM Fusion does not publish prebuilt modules for every kernel: `akmods` builds them
locally on first boot. If a new kernel breaks the driver build, you only find out after
rebooting, with a black screen or no graphics acceleration.

The only reliable way to know whether the driver is "ready" is to try building it.
`kernel-manager` does this ahead of time, in a temporary directory, **without installing
anything and without root**:

1. it downloads `kernel-devel` for the new kernel (if not already installed) and extracts it;
2. it uses the latest available version of `akmod-nvidia` /
   `xorg-x11-drv-nvidia-kmodsrc` (if there is a driver update, that is what it tests);
3. it prepares the sources with `rpmbuild -bp` on the akmod's original spec, so with the
   same patches and the same choice between the *open* and *closed* module that akmods
   would make;
4. it builds the module with `make` and checks that `nvidia.ko` is produced.

The result is cached, so the test is not repeated until the kernel, driver, GPU or rpm
macros change.

## Requirements

- Fedora with **dnf5** (locking relies on `/etc/dnf/versionlock.toml` and the
  `dnf versionlock` command)
- Python 3.11+ with `python3-rpm`
- `akmod-nvidia` from RPM Fusion, installed
- build tools: `rpm-build`, `make`, `gcc`, `cpio`, `tar`, `xz`
- `pciutils` (for `lspci`)
- at least one installed `kernel-devel` (usually the one for the running kernel)
- `sudo` for the commands that modify the system (`lock`, `unlock`, `upgrade`)

If a required command or package is missing, the script reports it.

## Installation

```bash
git clone https://github.com/netpaolo/fedora-kernel-manager.git
cd fedora-kernel-manager
./kernel-manager install
```

The script is **copied** to `~/.local/bin/kernel-manager`. If `~/.local/bin` is not in
your `PATH`, add this to `~/.bashrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Since it is a copy, run `./kernel-manager install` again after changing the original.

## Usage

```
kernel-manager [command]
```

| Command   | What it does |
|-----------|--------------|
| `status`  | Shows the running and installed kernels, the state of the NVIDIA module for each, the loaded driver and the lock state. Local information only: no network, no sudo. |
| `check`   | Checks whether there is a new kernel and whether the NVIDIA driver builds against it (test in a temporary directory). Does not modify the system. |
| `upgrade` | Same as `check` and, if the driver builds: removes the lock, upgrades the kernel and NVIDIA packages, waits for akmods to build the module and locks the new version. |
| `lock`    | Locks the running kernel with `dnf versionlock`. |
| `unlock`  | Removes the kernel lock. |
| `clean`   | Deletes cached results and logs (the test will be run again). |
| `install` | Copies the script to `~/.local/bin/kernel-manager`. |
| `help`    | Shows the help (also when no command is given). |

### Typical workflow

```bash
kernel-manager lock       # once: lock the current kernel
kernel-manager check      # periodically: is there a new kernel? does the driver build?
kernel-manager upgrade    # if the check is OK: upgrade and lock again
```

With the kernel locked, a regular `sudo dnf upgrade` updates everything except the
kernel; moving to a new kernel only happens through `kernel-manager upgrade`, after
verifying that the driver builds.

## How it works

### Which kernel is checked

The latest among those available in the repositories and those already installed, if it is
newer than the running kernel. This also covers a kernel that is installed but not yet
booted. If the repositories are unreachable, only installed kernels are considered.

### Locked packages

All installed `kernel*` packages at the kernel's version are locked and upgraded together,
**except**:

- `kernel-headers` and `kernel-cross-headers` (needed by ordinary programs through
  `glibc-devel`, not by akmods, and must be free to update);
- `kernel-debug-*` (debug variant, not used).

`upgrade` also updates `akmod-nvidia`, `xorg-x11-drv-nvidia*` and the installed `nvidia-*`
packages (except `nvidia-gpu-firmware`).

### Safety

- During `lock` and `upgrade`, `/etc/dnf/versionlock.toml` is backed up before the lock is
  touched: if something goes wrong (error, `dnf` cancelled, Ctrl-C) the previous
  configuration is restored, so the kernel is never left unlocked by mistake.
- Commands that modify the system (`dnf`, `versionlock`, `akmods`) are never killed
  halfway: Ctrl-C is recorded and the script exits only once the running command has
  finished.
- A `make` failure caused by the system (disk full, out of memory) is reported as an error,
  not as a driver incompatibility.
- The dependencies of a downloaded `kernel-devel` are checked before the test, so that a
  missing dependency is not mistaken for an incompatible driver.

### After the upgrade

`upgrade` waits up to 15 minutes for the `akmods@<kernel>.service` service. If it does not
start, fails or builds an old version of the module, the script runs
`akmods --force --kernels <kernel>` directly. Only when the `kmod-nvidia` module for the new
kernel is installed and matches `akmod-nvidia` does the script say it is safe to reboot.

### If the driver does not build

`check` suggests locking the kernel (`kernel-manager lock`) if it is not locked yet, and
shows the first build errors with the path to the full log. If the incompatible kernel is
**already installed**, it suggests how to keep booting the current one:

```bash
sudo grubby --set-default /boot/vmlinuz-<running-kernel>
```

or the `sudo dnf remove ...` command to remove the new kernel.

## Files

| Path | Contents |
|------|----------|
| `~/.cache/fedora-kernel-man/results.json` | Test results, per kernel + driver version + configuration (GPU and rpm macros) |
| `~/.cache/fedora-kernel-man/build-*.log` | Test build log |
| `~/.cache/fedora-kernel-man/prep-last.log` | Log of the last `rpmbuild -bp` |
| `/var/tmp/fedora-kernel-man.*` | Temporary working directory (deleted at the end; honours `TMPDIR`) |
| `/etc/dnf/versionlock.toml` | dnf versionlock locks |
| `/var/cache/akmods/nvidia/` | akmods logs |

The cache honours `XDG_CACHE_HOME`.

## Exit codes

| Code | Meaning |
|------|---------|
| `0`  | OK (no new kernel, or the driver builds / upgrade succeeded) |
| `10` | The NVIDIA driver is not compatible with the new kernel |
| `20` | Error (missing command, network, sudo, interruption, ...) |

The exit codes make it possible to automate the script, for example from a systemd timer
or cron with `kernel-manager check`.

## Author

**Paolo Raccuglia**

## License

Copyright (C) 2026 Paolo Raccuglia

This program is free software, distributed under the terms of the
**GNU General Public License version 3** (or, at your option, any later version),
published by the Free Software Foundation. It is distributed without any warranty.
The full text is in the [`LICENSE`](LICENSE) file or at
<https://www.gnu.org/licenses/gpl-3.0.html>.
