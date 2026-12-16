# Noodle Rush Windows playtest

Public offline playtest builds of **Noodle Rush** (Lanzhou hand-pulled beef noodles) for Windows x64, delivered through the EXPLe Arcade launcher.

[Playtest releases](https://github.com/GeorgeQLe/lanzhou-noodle-rush-downloads/releases) · [Play in the browser](https://lanzhou-noodle-rush.vercel.app)

## Install

Install and play from the **EXPLe Arcade** launcher, which downloads, verifies and updates this game. The releases here are the launcher's feed: one prerelease per build (`lanzhou-noodle-rush-<buildId>`, a manifest plus chunked packs) and a channel release (`lanzhou-noodle-rush-channel-playtest`) holding the pointer the launcher reads. They are not a standalone installer. No internet connection is required to play once installed.

## Known issues

This is an **unsigned early playtest**. On PCs with **Windows Smart App Control** turned on (the default on many new Windows 11 installs), the unsigned `LanzhouNoodleRush.exe` may be blocked with "An Application Control policy has blocked this file" until builds are signed. Windows may also show a SmartScreen prompt.

Your stars and coins are saved in `%APPDATA%\Noodle Rush`; browser saves are separate.
