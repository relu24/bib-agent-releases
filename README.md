# bib-agent

A native window for [Claude Code](https://docs.anthropic.com/en/docs/claude-code): projects
and threads beside each other, the transcript streamed as it is written, tool calls as quiet
lines that open, permissions answered in place, and a prompt box that takes files and
pictures. Built on bibui; Wayland, one Native AOT binary
for x86_64 Linux, no runtime, no telemetry. It runs the `claude` you have installed, and
nothing leaves the machine except what `claude` itself sends.

This repository holds the prebuilt binary only.

## Install (Arch)

Add to `/etc/pacman.conf`

    [bib-agent]
    SigLevel = Optional TrustAll
    Server = https://github.com/relu24/bib-agent-releases/releases/download/repo

then `sudo pacman -Sy bib-agent` (or `yay -S bib-agent`); `sudo pacman -Syu` (or `yay`)
updates it.

It needs `claude` on PATH (the `claude-code` package, or Anthropic's installer) and a
Wayland desktop.

## Licence

The binary may be used free of charge, without warranty. It includes bibui (Apache-2.0),
JetBrains Mono (SIL Open Font License 1.1) and the .NET runtime (MIT); the texts are
installed in `/usr/share/licenses/bib-agent/`.
