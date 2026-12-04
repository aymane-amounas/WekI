---
title: WekI
description: An offline Wikipedia reader that syncs newer articles when you are back online.
date: 2026-11-21
featured: true
tags:
  - Python
  - SQLite
  - Kiwix
---

WekI is an offline Wikipedia reader that does not go stale. The offline part is already solved: a Kiwix ZIM archive is a full Wikipedia snapshot in one file that you read with no network. The problem is the word snapshot. The moment you make it, it starts aging.

So WekI keeps a small SQLite database next to the archive. You read the snapshot anywhere, offline, and when you are back online it pulls newer articles and changes into the database. The updates live separately, so the original ZIM is never touched. Search covers both sources, and an interrupted sync just stays queued for next time.

Where it stands: experimental, v0.1.0-alpha.1, single-user. Simple English Wikipedia (around 400 thousand articles on disk) is the practical target and it works. Full English at real scale is a different animal and is not there yet. It runs on your machine against your own archive, so there is no hosted demo. GPL-3.0.
