---
title: Welcome
---
# Welcome

This is my field guide to the tools behind everyday systems administration: installing Linux from a bare USB stick, keeping projects in Git, managing SSH and GPG keys, and getting comfortable in the terminal. These are the fundamentals that sit underneath any software you'll ever build, and they're rarely taught properly.

It started as a pile of scattered text files I kept going back to, and grew into this site. Every page tries to explain the *why* behind each command, not just the command itself, so that the next time something breaks you have a fighting chance of working out what went wrong.

## Where to start

**Setting up a machine from scratch**

- [Bootable USB](SysAdmin/bootable_usb.md): write an installer to a USB stick, for Linux or Windows.
- [Arch Linux](SysAdmin/Arch.md): a complete Arch install, step by step, with the reasoning behind each step.
- [i3wm](SysAdmin/i3wm.md): a lightweight tiling window manager on a ThinkPad, brightness keys and all.
- [Bluetooth](SysAdmin/bluetooth.md): pairing and connecting devices from the command line.

**Working with code**

- [Git](Git.md): from your first commit to rebasing and pull requests.
- [SSH and GPG](SSH_GPG.md): keys for GitHub and for servers, juggling several accounts, signed commits.
- [GPG in everyday use](GPG_everyday.md): password-locked files, private messages, checking that a download is genuine.
- [Docker](Docker.md): packaging a small Python app into a container.

**Living in the terminal**

- [Starting Shell Programming](SysAdmin/Starter.md): `$PATH`, and where to put your own scripts and programs.
- [Tweaking the System](SysAdmin/Tweaks.md): screen resolution, symlinks, uninstalling software, aliases.
- [Tools](SysAdmin/Tools.md): converting documents with Pandoc, torrents with rtorrent, watching the GPU with nvidia-smi.
- [Connecting to a GPU cluster](SysAdmin/Cloud.md): SSH into a cloud GPU machine, move files back and forth, run Jupyter remotely.

**About this site**

- [MkDocs](MkDocs.md): how this site is built, and how to add a page to it.
- [Links](Links.md): the books, courses and resources that helped me along the way.

## How to read these notes

- **Search everything:** press `/` (or `s`) anywhere on the site and start typing.
- **Copy, don't retype:** every command box has a copy button in its top-right corner.
- **Linux first:** commands assume a Linux shell unless a page says otherwise. Where Windows (PowerShell) does things differently, the pages point it out.
- **Swap in your own values:** names like `your-username`, `john@doe.net` or `/dev/sda` are placeholders. Replace them with yours.

> **Read before you paste.** A few commands here wipe disks or rewrite history. The pages always warn you, but it's still on you to check that `/dev/sda` is really the disk you mean.

## A work in progress

These are living notes, not a finished textbook. Some pages are polished, others are still rough around the edges, and a few are little more than a title waiting for content. The source lives on [GitHub](https://github.com/angelobattaglia/sysadmin): if you spot a mistake or something that's out of date, an issue or a pull request is very welcome.
