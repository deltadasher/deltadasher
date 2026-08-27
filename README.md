<div align="center">

<img src="./assets/boot-sequence.svg" width="100%" alt="DeltaDasher boot sequence" />

<br>

<code>ARCH</code>&nbsp; <code>OBARUN</code>&nbsp; <code>S6 / 66</code>&nbsp; <code>ENLIGHTENMENT</code>&nbsp; <code>MOKSHA</code>&nbsp; <code>WHY IS PID 1 DOING THAT</code>

</div>

---

```console
$ whoami
deltadasher — Linux enthusiast and habitual violator of intended use cases

$ cat /etc/motd
I like systems that start minimal, stay fast, and explain what they're doing.
If a computer needs seventeen layers of abstraction to draw a window, I am
going to become personally involved.
```

<table>
<tr>
<td width="50%" valign="top">

### `/proc/interests`

```yaml
init:
  - s6
  - 66
  - anything_not_systemd

desktop:
  - Enlightenment
  - Moksha
  - lightweight_weirdness

obsessions:
  - ricing
  - dotfiles
  - performance
  - obscure_distros
  - understanding_the_stack
```

</td>
<td width="50%" valign="top">

### `systemctl status delta.service`

```text
Unit delta.service could not be found.

Good.

supervision: s6
state:       experimenting
uptime:      questionable
bloat:       hunted for sport
yak status:  being shaved
```

</td>
</tr>
</table>

## `~/what-i-do`

I mostly mess with **Arch and systemd-free Linux**, especially Obarun, s6/66,
lightweight desktop environments, ricing, dotfiles, and performance optimization.

This profile is where configurations escape containment: desktop experiments,
aggressively specific scripts, questionable optimizations, and small projects I
started because existing software annoyed me exactly once.

```diff
+ systems that are small, legible, fast, and honest
+ desktops with personality
+ tools that do one thing without founding a framework
+ configurations refined far beyond reasonable necessity

- mystery daemons
- abstraction lasagna
- 900 MB applications that display six buttons
- minimalism that makes the machine miserable to use
```

## `tail -f /var/log/current-obsessions`

```text
[ACTIVE] pushing s6/66 further on a daily-driver desktop
[ACTIVE] treating Enlightenment and Moksha as serious environments
[ACTIVE] finding Linux distributions assembled by approximately four people
[ACTIVE] making desktops lighter without reducing them to a gray rectangle
[QUEUED] whatever breaks next
```

<details>
<summary><strong>Open the forbidden configuration file</strong></summary>

<br>

```sh
#!/bin/sh

while computer_is_annoying; do
    understand_the_problem
    remove_unnecessary_layer
    write_suspiciously_specific_tool
    rice_it
done
```

> The goal is not to use the fewest resources possible.  
> The goal is to know where the resources went.

</details>

---

<div align="center">

```text
start minimal  ::  understand the system  ::  add only what earns its place
```

<sub>If it was not meant to do that, the documentation should have been more explicit.</sub>

</div>

