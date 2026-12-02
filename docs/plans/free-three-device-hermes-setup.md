---
title: "How I Built a Small Personal AI Setup with Hermes, Syncthing, and Obsidian"
status: ready-for-pr
source: "Private raw setup notes (not included in the site repository)"
destination: "blogs/"
draft: "docs/drafts/small-personal-ai-setup-hermes-syncthing-obsidian.md"
---

# Editorial plan: personal Hermes setup

## Recommendation

Turn the raw 5,300-word, 1,700-line setup manual into a concise, experience-led website article with a few useful setup steps—not a verbatim command encyclopedia. The strongest story is the architecture choice: keep each Hermes installation independent, share only a small, curated body of Markdown context, and use the phone as a practical access point.

This supports the site's AI-native-builder angle, but is less differentiated than the older roadmap's queued VisayasGrid stories. Keep it focused on a real setup and what was learned; do not widen it into a generic AI-agent primer.

## Working title and promise

**Working title (set by Julius):** *How I Built a Small Personal AI Setup with Hermes, Syncthing, and Obsidian*.

**Reader promise:** show beginners how Julius's Mac, Android phone, and Oracle VPS work together: Hermes runs on the Mac and VPS; the phone is for daily notes and SSH access to the VPS agent; Syncthing shares the selected vault across all three. Be honest about costs, reliability, and the phone's actual role.

## Agreed editorial direction

- **Audience:** beginners comfortable following terminal instructions.
- **Angle:** a practical guide grounded in Julius's working setup, not a hypothetical recipe.
- **Detail level:** explain the architecture, include essential commands, and link to current official documentation rather than reproducing every command and troubleshooting branch.
- **Provider/cost:** use Oracle Cloud as the example, with clear caveats that free-tier availability and limits can change and model access may cost money.
- **Phone's role:** Android is not a separate Hermes installation. Julius uses Termux to SSH into the VPS agent and Obsidian on Android to add daily journal entries and notes to the synchronized vault.

Avoid promising a completely free setup. Compute may fit a provider's current free allowance, but model access, storage/network use, and account limits may still have costs or constraints.

## Editorial angle

Lead with the motivation and the constraint: make a useful personal-agent environment from devices already owned, without synchronizing credentials or coupling every machine to one laptop. Then show the smallest working architecture and the trade-offs. Use the firsthand story only for steps and outcomes Julius can confirm were actually tested.

The core distinction is **shared knowledge, separate agents**:

- MacBook: primary workstation with a working Hermes installation.
- VPS: an always-on Linux host with Hermes CLI available over SSH and Syncthing; the article does not claim Hermes runs as a persistent service.
- Android: Obsidian and Syncthing-Fork for notes/sync plus Termux SSH access to the VPS agent; no separate Hermes installation.
- Shared data: a deliberately small, non-sensitive Markdown context folder—not the whole personal Obsidian vault.
- Keep Hermes configuration, auth, profiles, and session data local to each installation; never sync secrets.

## Proposed structure

1. **The problem I wanted to solve** — access useful context from more than one device without paying for or maintaining a large server.
2. **The device layout** — show the three devices, their roles, and what is synchronized. Make clear that three devices does not mean three Hermes installations.
3. **Why I separated agent state from shared notes** — independent configs and histories; a small, curated Markdown folder as the portable layer.
4. **The setup, reduced to the essential sequence** — provision a currently eligible VPS; secure SSH; connect Syncthing devices; share only the selected folder; test a round-trip; install/configure Hermes on supported systems. Link to official install docs instead of reproducing every package command.
5. **What did and did not work** — Julius reports Hermes working on Mac and VPS, Syncthing working across all three devices, Obsidian opening the synced vault on Android, and Android↔VPS sync working with the Mac off. Explain how Android SSH access avoids needing to open the laptop. Keep plans/checklists distinct from completed tests.
6. **The trade-offs** — free-tier availability and resource limits; hosted model charges; small-server constraints; Syncthing conflict copies and deletion propagation; Android background limits.
7. **Security and maintenance** — SSH-only management UI, credentials kept local, separate backups, and a narrow shared folder. Finish with the simplest useful version before adding gateways or automation.

Target a compact 6–8 minute read. Move detailed command sequences, long troubleshooting lists, generic terminal lessons, duplicated prompts, and full checklists to official documentation links or omit them.

## Required fact and safety checks before drafting/publishing

- **Android Hermes:** On 2026-12-02, the official Hermes Termux page documented stable and canary package channels but said the package was currently broken and a fix was in progress. Julius confirms Android is not running a separate Hermes installation. Recheck the official status before release; describe Android as a notes/SSH device, not a third Hermes runtime.
- **Always-on wording:** Julius reports that the VPS remains online and Hermes CLI is available over SSH. He has not verified a persistent Hermes service or messaging bot; do not imply that one runs unattended.
- **Oracle claims:** The current Always Free documentation limits Always Free compute to the tenancy's home region and warns that capacity may be unavailable. Avoid exact shape, allowance, and cost claims unless they are checked again at release. Do not present the free tier as guaranteed availability.
- **Syncthing:** Describe it as peer-to-peer file synchronization, not a backup. Its official docs say remote edits/deletions propagate; versioning is not a substitute for an independent backup. Device discovery/relay infrastructure may be involved even though file data is encrypted in transit.
- **Vault scope:** The raw notes include a private local vault path. Do not expose it or recommend syncing the whole canonical vault. Use a generic example path for a small, curated folder and explain that sensitive notes should stay out of it.
- **Test evidence:** Julius confirms the main Mac/VPS/Android setup and cross-device sync work, including Android↔VPS synchronization with the Mac off. Do not claim that the Hermes process itself was tested running unattended.
- **Model costs and credentials:** Make clear that Hermes is open source but inference may not be free. Never include keys, tokens, private IPs, device IDs, or personal SSH paths.
- **Commands and product status:** Re-check Hermes, Syncthing, Termux, Ubuntu, and Oracle commands against their live official docs at publication; commands and package availability age quickly.

## Publication integration

Slug: `small-personal-ai-setup-hermes-syncthing-obsidian.html`.

The article page and registrations are staged in the repository: `build.py`, `sync.py`, homepage selected writings, the writing card and `ItemList` in `pages/writings.html`, `feed.xml`, and `sitemap.xml`. The visible date, `Article` JSON-LD, RSS `pubDate`, and sitemap date use 2026-12-02. The post remains unmerged and undeployed.

## Pull request plan

- **Proposed title:** Add personal AI setup article
- **Scope:** finalized article HTML, homepage and writing-index links, build/sync registries, RSS, sitemap, and the matching source draft/plan notes.
- **Checks:** `make validate`, `make test`, `git diff --check`; review local links, metadata/date agreement, and the complete diff.
- **Out of scope:** deployment, unrelated `.DS_Store` changes, and any change to the user's other untracked draft/plan work.

## Sources reviewed (2026-12-02)

- Raw source: private setup notes, not included in the site repository (read only).
- Hermes Android / Termux status: https://hermes-agent.nousresearch.com/docs/getting-started/termux
- Hermes installation: https://hermes-agent.nousresearch.com/docs/getting-started/installation
- Hermes quickstart and gateway setup: https://hermes-agent.nousresearch.com/docs/getting-started/quickstart and https://hermes-agent.nousresearch.com/docs/user-guide/messaging
- Oracle Cloud Free Tier: https://www.oracle.com/cloud/free/ and https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm
- Syncthing security: https://docs.syncthing.net/users/security.html
- Syncthing FAQ / backup guidance: https://docs.syncthing.net/users/faq.html
- Syncthing community Android apps: https://docs.syncthing.net/users/contrib.html
