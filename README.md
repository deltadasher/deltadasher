<div align="center">

<img src="./assets/boot-sequence.svg" width="100%" alt="DeltaDasher boot sequence" />

<br>

<code>ARCH</code>&nbsp; <code>WAYLAND</code>&nbsp; <code>NIRI</code>&nbsp; <code>QUICKSHELL</code>&nbsp; <code>RUST</code>&nbsp; <code>C++20</code>&nbsp; <code>ZERO TELEMETRY</code>

</div>

---

```console
$ whoami
deltadasher — Linux desktop builder and habitual violator of intended use cases

$ cat /etc/motd
I build desktop shells, shader engines, and suspiciously specific Linux tools
because existing software annoyed me once and I took it personally.
If a desktop needs seventeen layers of abstraction to draw a bar, I am getting involved.
```

## `~/projects`

| Project | Stack | What it is |
| :--- | :--- | :--- |
| **[Tonantzintla](https://github.com/deltadasher/Tonantzintla)** · [Site](https://deltadasher.github.io/Tonantzintla/) · [Uranus](https://github.com/deltadasher/Tonantzintla/blob/Uranus/README.md) | `QML` `Rust` `Python` `GLSL` | Fluid, zero-telemetry Quickshell desktop shell for Niri & Hyprland — configurable bar, orbital wallpaper browser, lock screen, media console, and a standalone KDE Plasma 6 theme (`Uranus`). |
| **[Undertow](https://github.com/deltadasher/Undertow)** | `Rust` `Qt 6` `WebGL2` | Interactive WebGL2 & HTML wallpaper engine for `wlr-layer-shell` compositors (Plasma, Hyprland, Niri, Sway, River — *not GNOME*), with 22 presets compiled straight into the binary. |
| **[Shellswitch](https://github.com/deltadasher/Shellswitch)** | `Rust` `Ratatui` | Transactional desktop-shell discovery and lifecycle switcher in a three-pane TUI — because swapping desktop shells shouldn't require a ritual sacrifice. |
| **[Murmur](https://github.com/deltadasher/murmur)** | `C++20` `Qt 6` `PipeWire` | Real-time microphone voice-effects console for games, Discord, and OBS on Linux and Windows. |

<table>
<tr>
<td width="50%" valign="top">

### `/proc/stack`

```yaml
compositors:
  - niri
  - hyprland
  - kwin (plasma 6)

languages:
  - QML / Qt 6 / GLSL
  - Rust
  - C++20
  - Python

distros:
  - Arch Linux
  - Obarun (s6 / 66)
  - not Artix (do not ask)
```

</td>
<td width="50%" valign="top">

### `blackhole status --user delta`

```text
user:           deltadasher
telemetry:      0 bytes
shell_count:    more than is medically advised
memory_budget:  450 MB (enforced)
bloat:          hunted for sport
gnome_support:  no
yak_status:     shaved to 0.5mm
```

</td>
</tr>
</table>

## `git diff ~/taste`

```diff
+ desktops that feel alive without eating 2 GB of RAM at idle
+ shaders, orbital UI, and motion with actual physics behind it
+ transactional installers that clean up after themselves
+ tools that do one job without founding a startup

- mystery background daemons
- abstraction lasagna
- 900 MB Electron apps that render six buttons
- "minimalism" that makes the machine miserable to use
```

<details>
<summary><strong>Open the forbidden dotfiles loop</strong></summary>

<br>

```sh
#!/bin/sh

while desktop_is_mildly_annoying; do
    read_the_wayland_protocol
    delete_unnecessary_layer
    write_entire_shell_instead_of_changing_one_setting
    tune_bezier_curves_for_four_hours
done
```

> The goal is not to use the fewest resources possible.  
> The goal is to know where every megabyte went.

</details>

---

<div align="center">

```text
start minimal  ::  understand the stack  ::  make it fluid
```

<sub>If it wasn't meant to do that, the protocol spec should have been more explicit.</sub>

</div>
