# Tether

Your Claude Code sessions, terminals and files on all your machines, in one window.
This repository holds the programs only.

## Linux server (x86-64)

```sh
curl -fsSL https://github.com/yasinhessnawi1/tether-releases/releases/latest/download/install.sh | sh
```

It goes into `~/.local/bin`, for your user only, without root. Then:

```sh
~/.local/bin/tether pair        # shows a code to type into Tether on your own computer
~/.local/bin/tether uninstall   # ends the pairing and deletes Tether and its files
```

Whoever types the code can open terminals on that machine as your user. It works once, for 10 minutes.
Machines talk to each other directly where they can, otherwise through a public relay that
cannot read the traffic.

Every download is checked against `SHA256SUMS` before it is installed. This is an early version.
The licences of the libraries it contains are in `THIRD-PARTY-LICENCES.txt` of each release.

Tether is an independent project and is not made or endorsed by Anthropic. It runs the
Claude Code you installed yourself.
