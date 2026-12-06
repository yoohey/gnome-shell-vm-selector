# VM Selector

[日本語](README.ja.md)

A GNOME Shell extension that lets you pick a KVM (libvirt) virtual machine from the top bar and connect to it.

![The VM list opened from the top bar](docs/menu.png)

- Shows `VM running/total` (for example `VM 1/3`) in the top bar, refreshed every 5 seconds.
- Click it to see the list of VMs.
  - **Left click on a running VM**: connect to its screen with `virt-viewer` (in a window; press F11 for fullscreen). If a window for the VM is already open, it is brought to the front instead of opening a new one.
  - **Left click on any other VM**: show its action buttons. A single click never starts a VM.
  - **Right click**: show the action buttons, whatever the state.
- The last item of the list opens Virtual Machine Manager (`virt-manager`).

### Power actions

Right-click a VM (or left-click one that is not running) to show its power buttons under it (click again to hide them). The buttons depend on the state of the VM:

![Action buttons of a running, a saved and a stopped VM](docs/power-actions.png)

| State | Buttons |
|---|---|
| running | Pause, Save, Shut down, Force off |
| paused | Resume and open, Resume (no screen), Save, Force off |
| stopped | Start and open, Start (no screen) |
| saved | Restore and open, Restore (no screen) |

- **Pause** freezes the VM (`virsh suspend`). It stays in memory; a **Resume** button continues it.
- **Save** writes the memory to disk and stops the VM, freeing the host memory (`virsh managedsave`). The next start (a **Restore** button) continues where it was. While saving, the VM shows `[saving]` and takes no actions.
- **Shut down** asks the guest OS to power off (`virsh shutdown`).
- **Force off** cuts the power at once (`virsh destroy`); unsaved data in the guest is lost.
- **Start and open** boots the VM and opens its screen. **Start (no screen)** boots it without opening a window.

## Why

On GNOME with Wayland, keys such as Super and Alt+Tab can be captured by the host even while a `virt-manager` console has focus. A standalone SPICE client, `virt-viewer`, used fullscreen (F11), passes keys to the VM much more reliably. This extension is a one-click launcher for `virt-viewer` from the top bar.

## Requirements

- GNOME Shell 50 or 51 (see `shell-version` in `metadata.json`; other versions are untested)
- libvirt (connects to `qemu:///system`) and `virsh`
- `virt-viewer` and `virt-manager`
- Your user must be able to manage `qemu:///system` (usually: member of the `libvirt` group)

Install the packages first:

| Distribution | Command | Status |
|---|---|---|
| Fedora | `sudo dnf install libvirt-client virt-viewer virt-manager` | tested (virsh was already present) |
| Ubuntu / Debian | `sudo apt install libvirt-clients libvirt-daemon-system virt-viewer virt-manager` | package names not tested |
| Arch | `sudo pacman -S libvirt virt-viewer virt-manager` | package names not tested |
| NixOS | `virtualisation.libvirtd.enable = true;` and `pkgs.virt-viewer`, `pkgs.virt-manager` | tested |

## Install (manual)

First make sure your user may manage libvirt, then log out and in again (otherwise the top bar shows `VM !`):

```bash
sudo usermod -aG libvirt $USER
```

Then:

```bash
git clone https://github.com/yoohey/gnome-shell-vm-selector.git
mkdir -p ~/.local/share/gnome-shell/extensions/vm-selector@yoohey
cp gnome-shell-vm-selector/{metadata.json,extension.js,stylesheet.css} \
   ~/.local/share/gnome-shell/extensions/vm-selector@yoohey/
```

Log out and log in again (once more, so GNOME Shell sees the new extension), then enable it:

```bash
gnome-extensions enable vm-selector@yoohey
```

## If you are not in the `libvirt` group

Without the group, every `virsh` call makes polkit ask for a password, so the extension does not poll in the background. The top bar shows `VM !` and the menu tells you what to do:

![The menu shown when the user is not in the libvirt group](docs/no-access.png)

- Run `sudo usermod -aG libvirt $USER` and log out and in again, or
- press **Try anyway** to make a single query. If it works (even with 0 VMs), normal polling starts.

## Troubleshooting

| Symptom | What to check |
|---|---|
| The top bar item does not appear | Did you log out and in after copying the files? `gnome-extensions info vm-selector@yoohey` should say `State: ACTIVE` (or `ENABLED`). |
| `VM !` | You are not in the `libvirt` group (see above). `id -Gn` shows your groups of the current session. |
| `VM 0/0` but you have VMs | The extension talks to `qemu:///system`. VMs created under `qemu:///session` (for example by GNOME Boxes) are not listed. Check with `virsh -c qemu:///system list --all`. |
| Clicking a VM does nothing | Is `virt-viewer` installed (`virt-viewer --version`)? |
| You are asked to allow inhibiting shortcuts every time a VM screen opens | See the section below. |
| Anything else | Look at the Shell log: `journalctl --user -b \| grep -i vm-selector`, or run `journalctl -f -o cat /usr/bin/gnome-shell` and reproduce. |

### "Allow inhibiting shortcuts" appears every time

`virt-viewer` asks GNOME for permission to pass keys such as Super to the VM. GNOME remembers the answer per application, but not for an application that has no matching `.desktop` file. If you have no `virt-viewer.desktop`, create one (verified on NixOS, not on other distributions):

```bash
mkdir -p ~/.local/share/applications
printf '%s\n' '[Desktop Entry]' 'Type=Application' 'Name=Virt Viewer' 'Exec=virt-viewer' \
  'Icon=virt-viewer' 'StartupWMClass=virt-viewer' 'NoDisplay=true' \
  > ~/.local/share/applications/virt-viewer.desktop
```

Log out and in again, and press **Allow** the next time the dialog appears; it will not be shown again. **Super+Escape** still gives the shortcuts back to the host.

## How it works

All commands are run asynchronously as argument arrays (no shell is involved), and are looked up in `PATH`:

| What | Command |
|---|---|
| List VMs | `virsh -c qemu:///system list --all --name` |
| State of a VM | `virsh -c qemu:///system domstate NAME` |
| Saved VMs | `virsh -c qemu:///system list --all --with-managed-save --name` |
| Power actions | `virsh -c qemu:///system start / suspend / managedsave / resume / shutdown / destroy NAME` |
| Connect | `virt-viewer -c qemu:///system NAME` (`-w` is added for a VM that is being started) |
| Open the manager | `virt-manager` |

Before polling, the extension checks that you are in the `libvirt` (or `libvirtd`) group (`id -Gn`).

## Known limitations

- Tested on NixOS (GNOME Shell 50.5 and 51.1) and Fedora Workstation (GNOME Shell 50.0). Commands are looked up in `PATH`, so other distributions such as Ubuntu should work too, but they are not verified.
- The connection URI is fixed to `qemu:///system`.
- The panel and menu text is English only.

## License

MIT (see `LICENSE`).
