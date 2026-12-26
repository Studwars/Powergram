<p align="center">
  <img src="icon.png" alt="PowerGram" width="96">
</p>
<h1 align="center">PowerGram</h1>
<p align="center">
  Grow your Instagram account with a real phone, from your Windows PC.
</p>
<p align="center">
  <a href="../../releases/latest"><b>Download the latest version</b></a> ·
  <a href="GUIDE.md"><b>Complete guide</b></a> (<a href="GUIDE.pdf">PDF</a>) ·
  <a href="LICENSE">Licence agreement</a>
</p>
<p align="center">
  <a href="README.md">Italiano</a> · <b>English</b>
</p>

---

PowerGram finds the people interested in what you post and interacts with them for you: it opens profiles, likes, follows and, after a few days, unfollows. It does this by **controlling the official Instagram app on an Android phone connected to the PC**, at the hours and within the limits you choose. Everything is done from a window, without typing commands.

![The PowerGram window with three example accounts](immagini/en/panoramica.png)

## Why a real phone

Your main account doesn't go through external sites or unofficial apps. Instagram receives the taps from its own app, on a real phone, and PowerGram is designed to use it as a person would:

- it takes pauses of ever-changing length between one action and the next;
- it taps a different point of the buttons each time and scrolls with gestures that always vary a little;
- it types text a bit at a time and stops to look at photos and videos;
- it works only in certain time windows, which start and end at different minutes each day;
- it stops between one round and the next and, normally, if Instagram signals a block.

That's why it's hard to tell its activity from a person's. Hard doesn't mean impossible: read [Before you start](#before-you-start).

## What it does

- **Engagement**: likes, follows, stories and, if you want, comments and messages.
- **Unfollow**: it unfollows those the bot had followed, never anyone in your whitelist.
- **Pace**: choose between Gentle, Normal and Fast, and PowerGram works out by itself how many follows, likes and unfollows to do. Experts can decide every number.
- **Filters**: you choose who is worth contacting (number of followers, posts, language, words in the biography...).
- **Support accounts**: one or more secondary accounts look for the right people, so the main one doesn't expose itself to do it. They can also work without a phone.
- **Shared and candidate bloggers**: the accounts to draw your audience from, with the yield of each and suggestions for finding new ones.
- **Statistics**: growth, daily activity and which sources bring people who follow back.

## Requirements

| | |
|---|---|
| **PC** | Windows 10 or 11, switched on while PowerGram works. Python isn't needed. |
| **Phone** | Android 7 or later, with a USB cable, its language set to English and no screen lock. Root isn't needed. |
| **Instagram on the phone** | Tested version: **300.0.0.29.110**. The guided setup takes you to the page to download it from. |
| **Browser** | Chrome or Edge, only for the login of support accounts without a phone. |
| **Internet** | To install, work and check the licence. **Mobile data** on the phone and a **4G or 5G proxy** for accounts without a phone are recommended: [why](GUIDE.md#the-connection). |
| **Instagram accounts** | Your own and, recommended, at least one support account. |

## Installation

1. From the [Releases](../../releases/latest) page download `PowerGram-<version>-setup.exe`.
2. Open it and choose the folder: `C:\PowerGram` is fine. Avoid Downloads and OneDrive.
3. Follow the guided setup: phone, Instagram and first account.
4. Open PowerGram from the desktop icon and carry on with the **[complete guide](GUIDE.md)**.

PowerGram uses Italian if Windows is in Italian, English otherwise. To change it, open the gear at the bottom left, then **Language · Lingua**.

**Updating:** close PowerGram, open the new setup and choose the same folder. Accounts, settings and history stay.

### If Windows blocks the file

The program doesn't have a digital signature yet, so Windows may show «Windows protected your PC».

1. Check that you downloaded it from this page.
2. Compare its SHA-256 fingerprint with the one written in the release. In PowerShell, from the file's folder: `Get-FileHash .\PowerGram-*-setup.exe`
3. If they match, press **More info → Run anyway**.

If a message about an «Application Control policy» appears, Smart App Control is active on the PC, and it blocks unsigned programs. To use PowerGram it would have to be turned off (Windows Security → App & browser control), but it protects the whole PC: it's up to you to decide.

## Trial and licence

The trial is complete and lasts **10 days**; it begins when you register the computer, the first time PowerGram starts. After that you need a licence, valid for one computer only. Prices and durations are on the program's **Licence** page. There is no automatic renewal.

To check the licence, the program sends the PC's name, the version, whether it's a virtual machine and three fingerprints of the computer from which the original data can't be recovered. It sends nothing about your Instagram accounts. The full privacy notice opens from the Licence page.

## Before you start

- **Automating an account breaks Instagram's Terms of Use.** It can lead to restrictions, suspension or closure of the account. PowerGram reduces the risk, but nobody can guarantee it won't happen.
- **Support accounts are the most exposed.** Use only accounts you can afford to lose, never the main one.
- **Caution matters more than the tool.** Start with low numbers and increase slowly: the guide explains how.
- PowerGram is not affiliated with Instagram or Meta, nor approved by them.

## Licence agreement

PowerGram is proprietary software: by downloading and using it you accept the [licence agreement](LICENSE), which includes an English translation. To tell others about it, share the link to this page, not the file. The components by other authors included in the program are listed, with their licences, in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

This repository contains only the downloads and the documentation, not the source code.
