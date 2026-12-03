---
title: "How I Built a Small Personal AI Setup with Hermes, Syncthing, and Obsidian"
status: finalized
slug: small-personal-ai-setup-hermes-syncthing-obsidian.html
last_fact_check: 2026-12-02
---

# How I Built a Small Personal AI Setup with Hermes, Syncthing, and Obsidian

*A practical look at what runs on my Mac, Android phone, and VPS—and what does not.*

I wanted to use Hermes from more than one place without turning this into a large infrastructure project. I already had a MacBook for development, an Android phone where I write notes and daily journal entries, and an Ubuntu VPS on Oracle Cloud.

The setup I use is simple: Hermes runs on the Mac and the VPS. Syncthing keeps a selected folder available across the devices. Obsidian opens that folder on the Mac and phone. On Android, Termux gives me an SSH connection to the VPS, where I can run the Hermes command-line interface without opening my laptop.

That last part is easy to misunderstand. My phone is not running a third Hermes installation. It is a notes and access device.

## The three-device layout

![Three devices share selected Obsidian notes through Syncthing: Hermes runs on MacBook and VPS; Android uses Termux for SSH.](small-personal-ai-setup-diagram.svg)

| Device | What runs there | What I use it for |
|---|---|---|
| MacBook | Hermes, Syncthing, Obsidian | Main workstation for coding and working with notes |
| Ubuntu VPS | Hermes, Syncthing | A Linux machine I can reach over SSH |
| Android phone | Obsidian, Syncthing-Fork, Termux | Capturing notes and connecting to the VPS |

Syncthing moves the folder I choose between the devices. Obsidian gives me a comfortable way to edit those Markdown files on the Mac and phone; on the VPS, Hermes can work with files directly.

The useful separation is between the notes I choose to share and each machine's Hermes installation. Synchronizing a notes folder does not automatically share the agent's conversation history or configuration. If you build this yourself, keep API credentials, SSH private keys, and Hermes authentication files out of the synchronized folder. For a new setup, I would start with a small folder of notes intended for the agent rather than sharing a whole personal vault by default.

## How I put it together

### 1. Make the VPS reachable first

I provisioned an Ubuntu server and set up SSH access. The exact Oracle Cloud options depend on your account and region, so check the current [Always Free resource limits](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) before creating an instance. Always Free resources are tied to a tenancy's home region, and capacity is not guaranteed when you need it.

From a terminal, the basic shape of an SSH connection is:

```bash
ssh username@your-server-address
```

If your key is not loaded through your SSH configuration, specify its path with `-i`. Replace the example values with your own; never paste a private key into a shared note or chat. Once the connection works from the Mac, I set up the same kind of access from Termux on Android.

### 2. Install Hermes on the machines that run it

I installed Hermes separately on the Mac and VPS, then configured a model provider for each. Use the current [Hermes installation guide](https://hermes-agent.nousresearch.com/docs/getting-started/installation) for the platform you are setting up instead of copying an old installer command from a blog post.

Hermes is open source, but that does not make model inference free. Your provider may charge for usage or require a subscription, and a cloud server can have costs outside its free allowance. Keep those costs separate when you estimate the price of the setup.

### 3. Pair the devices in Syncthing

I installed Syncthing on the Mac, VPS, and Android device, paired the devices, and shared the folder I wanted available on each one. On Android, I use Syncthing-Fork, which the project lists among its [community GUI options](https://docs.syncthing.net/users/contrib.html). Check current availability before setting it up; community apps can change.

After the initial transfer, I tested edits in both directions rather than assuming that a connected-device indicator meant the whole setup worked. I also checked Android-to-VPS sync with the Mac turned off. That worked: when I open Syncthing on the phone and give it a few seconds, the phone and VPS catch up without relying on the Mac.

For your own setup, create a small test file, change it on one device, and confirm the change arrives on the others. Then repeat with the Mac off. Do this before moving important notes into the folder.

### 4. Open the folder in Obsidian and reach Hermes from the phone

On the Mac and Android, I open the synchronized folder as an Obsidian vault. The VPS does not need the Obsidian app; it can read the Markdown files on disk.

To use Hermes from the phone, I open Termux, SSH into the VPS, and run Hermes there:

```bash
ssh username@your-server-address
hermes
```

That gives me a way to work with the VPS CLI without opening the MacBook. It is not the same as running Hermes locally on Android. The [official Hermes Termux page](https://hermes-agent.nousresearch.com/docs/getting-started/termux) now documents stable and canary package channels, but also says the package is currently broken and a fix is in progress. Check the page again before trying a native Android install.

## Things to watch out for

An always-on VPS is not automatically an always-on AI assistant. What I tested is narrower: I can connect to the VPS over SSH and launch Hermes when I need it. I have not verified a persistent Hermes service or messaging bot. If that is what you want, start with the separate [Hermes gateway guide](https://hermes-agent.nousresearch.com/docs/user-guide/messaging) and verify the service itself.

Syncthing is also not a backup. It synchronizes file changes, including deletions, and it may create conflict copies when devices edit the same file before syncing. The [Syncthing FAQ](https://docs.syncthing.net/users/faq.html) explains this behavior. Keep a separate backup of anything you would not want to lose.

Android can pause background apps, so do not assume Syncthing will run continuously with the screen off. Test the behavior on your own phone and adjust its battery settings if needed. My tested workflow is simpler: open Syncthing, wait for the sync to finish, then open Obsidian or connect to the VPS.

## The setup I would start with

If you want to try something similar, start with the smallest useful version: get SSH working, install Hermes on the Mac and VPS, share one non-sensitive notes folder with Syncthing, and open it in Obsidian on the phone. Test sync with the laptop off. Leave native Android Hermes, messaging gateways, and extra automation for later.

That is enough to make the phone useful: I can add a note when I am away from the laptop, and I can reach the VPS agent when I want a terminal session. The setup is modest, but I understand what each device is doing and where the limits are.

---

## Editorial notes (not article copy)

- Finalized Markdown source; the corresponding article page and discovery links are staged in this change. Nothing has been deployed.
- No private vault path, IP address, device ID, or credential is included.
- Rechecked on 2026-12-02: Hermes's official Termux page documents stable and canary package channels but says the package is currently broken and a fix is in progress; Syncthing's contributions page lists Syncthing-Fork and BasicSync; Oracle's Always Free compute resources are limited to the tenancy's home region and capacity may be unavailable. Recheck these volatile details on publication day.
- Julius confirmed that the Android client used is Syncthing-Fork.
- Added `small-personal-ai-setup-diagram.svg` to this draft and the article HTML. The writing index, feed, and sitemap were not changed.
