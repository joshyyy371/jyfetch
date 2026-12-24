<img width="570" height="200" alt="2026-12-24_12_41_36" src="https://github.com/user-attachments/assets/4eec40af-e8a0-4698-9e5a-9a4a0286ce60" />
<h1>Jyfetch</h1>
a simple (mostly) POSIX oriented fetch tool inspired by pfetch<br>
extremely lightweight and one file only.<br>
<br>
it features a configuration file which is normally placed at<br>
~/.config/jyfetch/config.json<br>
<br>
and looks like this when first generated:

```json
{
  "logo": {
    "type": "auto",
    "source": "auto"
  },
  "modules": [
    "title",
    "os",
    "host",
    "kernel",
    "uptime",
    "shell",
    "de",
    "wm",
    "cpu",
    "memory",
    "disk",
    "colors"
  ]
}
```
# BEWARE!
parts of this project are AI assisted, particularly the BSD detection and module compatibility outside of Linux.<br>
"do not use this 'slop' if you're an Anti-AI folk!"

# Compatibility
```text
Supported -
NixOS (always tested)
FreeBSD (regularly tested)<br>

Theoretically supported -
Android (previously tested, not recently verified)
HDXI (previously tested, wont be recently verified)
Puppy Linux (previously tested, not recently verified)
Any Linux Distro

I guess -
OpenBSD
NetBSD
Derive Linux

I DOUBT IT -
plan9

note: compatibility may vary due to dependencies
```

# Supported Logos

```text
Normal -
NixOS
Debian
Derive
Arch
Artix
Alpine
Bedrock
CachyOS
FreeBSD
NetBSD
HDXI
OpenBSD
Linux Mint
Gentoo
Puppy
antiX
Ubuntu
Fedora
Void
postmarketOS / Nura
Slackware
openSUSE Tumbleweed
openSUSE / SLES
Crux

Cosmetic -
plan9

Desktop E. -
de-plasma
de-kde
de-xfce
de-mate
```
