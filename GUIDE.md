# PowerGram guide

This guide starts from scratch: you don't need to know PowerGram or have any experience with bots. By the end you'll have a main account that interacts every day with people interested in what you post, and one or more support accounts that find them.

It follows the latest published version. The accounts and numbers in the screenshots are made up: they're there to help you recognise the pages, not to promise results.

*[Questa guida in italiano](GUIDA.md)*

## Contents

1. [How it works, in short](#1-how-it-works-in-short)
2. [Why a real phone makes the difference](#2-why-a-real-phone-makes-the-difference)
3. [The risks, stated plainly](#3-the-risks-stated-plainly)
4. [What to prepare](#4-what-to-prepare)
5. [Installation](#5-installation)
6. [Finding your way around](#6-finding-your-way-around)
7. [The main account](#7-the-main-account)
8. [Support accounts](#8-support-accounts)
9. [Shared bloggers](#9-shared-bloggers)
10. [Giving the main account the people found](#10-giving-the-main-account-the-people-found)
11. [Follower check](#11-follower-check)
12. [Candidate bloggers](#12-candidate-bloggers)
13. [Everyday use](#13-everyday-use)
14. [Reading the results and improving](#14-reading-the-results-and-improving)
15. [A plan for the first month](#15-a-plan-for-the-first-month)
16. [If something goes wrong](#16-if-something-goes-wrong)
17. [Licence, backups and updates](#17-licence-backups-and-updates)
18. [Glossary](#18-glossary)

---

## 1. How it works, in short

On Instagram, when you like the posts of someone interested in your topics, or follow them, they often come and see who you are. If they like your profile, they follow you. PowerGram does this work steadily, every day, choosing people by the criteria you set.

The work is split between two kinds of account:

| | Main account | Support account |
|---|---|---|
| **What it is** | The one you want to grow | One or more secondary accounts |
| **What it does** | Likes, follows, stories, unfollows | Looks for the right people and puts them on a list. If you want, once a day it also checks who has started following the main account |
| **How it works** | In the official app, on a real phone | Without a phone (via API) or on a phone |
| **Risk** | Low, if you stay cautious | Higher: it must be an account you can afford to lose |

And here is the whole path:

<img src="immagini/en/percorso.png" alt="The path in six steps. The support accounts: 1, Candidate bloggers, new accounts suggested by Instagram; with «Put on trial» they move to 2, Shared bloggers, whose followers are read; 3, the Filters keep only the suitable profiles. 4, the List of people found passes them to the main account, which on the phone does 5, likes and follows: whoever is interested follows you. After a few days, 6, unfollow, to keep your following stable. There is also an optional step, once a day: the Follower check reads the new followers, works out which bloggers bring people who follow back and finds new Candidate bloggers." width="820">

In PowerGram a **blogger** is any account whose followers resemble the audience you want to reach: a creator, a shop, a magazine, an association.

The dashed box is **optional**: once a day a support account looks at who has started following you. That tells you which bloggers bring people who follow back, and the program looks for new ones by itself ([chapter 11](#11-follower-check)).

You don't have to turn everything on at once. The main account can also work alone; add the support accounts once the rest is running.

## 2. Why a real phone makes the difference

Many growth services connect to Instagram from a server, with programs that pretend to be the app. That behaviour leaves technical traces.

For your main account, PowerGram does something else: **it taps the screen of a real phone, inside the official Instagram app**. The requests that reach Instagram are made by its own app, from your phone and your connection.

The way it uses the app is also designed to resemble a person's:

- **Pauses that always differ.** A random time passes between one action and the next, never the same.
- **Varying taps and gestures.** The point tapped inside a button changes every time, and so do the length and speed of the scrolls.
- **Gradual typing.** Text is typed a bit at a time, not pasted all at once.
- **Time to look.** It stops on photos and videos, flips through carousels and, if you want, watches stories.
- **Believable hours.** It works in time windows that, each day, start a little later and end a little earlier, at random.
- **Rest.** After every round it stops, usually for about an hour.
- **Choices that aren't mechanical.** It doesn't open everyone or follow everyone: it works with probabilities, not fixed rules.
- **Memory.** It remembers who it has already interacted with and avoids going back to them over and over.
- **A brake.** With the normal settings, if Instagram signals a block, it stops.

The result is that, at a reasonable pace, it is **hard for Instagram to recognise a bot** in what PowerGram does.

What can still give you away is **quantity**: nobody follows hundreds of strangers a day, even with the right pauses. That's why this guide insists on low numbers.

**Where the requests come from** matters too: several accounts working at once from the same connection stand out. That's why I always recommend the mobile network ([chapter 4](#the-connection)).

## 3. The risks, stated plainly

- Automating an account **breaks Instagram's Terms of Use**. It can lead to temporary restrictions, suspension or closure of the account. PowerGram lowers the likelihood; it doesn't remove it.
- **Instagram doesn't publish its limits.** The numbers in this guide are cautious starting points, not guaranteed thresholds.
- **Support accounts are at greater risk.** They open hundreds of profiles and, if they work via API, don't use the official app. Treat them as expendable.
- **A brand-new account is more fragile.** Use it by hand for a few weeks before automating it.

Three rules never to break:

1. Don't use the main account to look for people. PowerGram won't let you: an account that scrapes can do only that.
2. If Instagram signals a block or asks for a verification, **stop for a few days**, then start again with lower numbers.
3. Don't use **Aggressive** or **Alien** on an account you care about: they don't stop when Instagram signals a block. That's why they only appear in Advanced mode.

## 4. What to prepare

### The PC

Windows 10 or 11. PowerGram works only while it's open, so the PC must stay on: turn off automatic sleep.

### The phone

An old Android phone set aside for this is fine, and is the most convenient choice. You need:

- **Android 7 or later.** On Android 6 Instagram refuses the login.
- **The phone's language set to English.** PowerGram finds its way by reading the app's labels, such as «Followers» and «Following».
- **No PIN, fingerprint or pattern** to unlock it.
- **At least 2 GB of memory** and about 1 GB of free space.
- A USB cable that carries data too, not just power.

Root isn't needed.

### The connection

Everything connected to your home Wi-Fi goes out to the internet with the **same IP address**. If many requests for several accounts reach Instagram from there at the same moment, Instagram may notice and find them suspicious. That's why I always recommend the **mobile network**:

| How the account works | Recommended connection |
|---|---|
| **With a real phone** | The **mobile data** of its SIM, with **Wi-Fi off**. The USB cable is only used to control it |
| **Via API, without a phone** | A **4G or 5G proxy**, that is, a service that sends the PC's requests out through a mobile network |

- **Keep the main account apart from the others.** Its phone uses its own SIM, the support accounts use the proxy: that way they don't share an address.
- **A different proxy for each API account.** Several accounts on the same proxy, or on the same phone, still have the same address: if you can't avoid it, keep them few and have them work at different times.
- **Watch the SIM's data allowance**: photos and videos use a lot of it.
- **Choose a reliable, paid proxy**, with an address that doesn't keep changing while the account is working. Avoid free ones.

The mobile network removes one suspicious signal, it doesn't make you invisible: a low pace and pauses are still necessary.

**Setting up the proxy.** Each API account has its own, on the **Sessions** page, below the login. Ask the provider for an **HTTP** proxy (SOCKS ones don't work) and write it in one of these ways:

- `user:password@address:port`
- `address:port:user:password`
- `address:port`, if it has no password

Then use the two buttons next to the field:

- **Test** checks that Instagram can be reached through that proxy, without using the account.
- **Save** stores it. It applies from the next time an operation starts.

Good to know:

- **What goes through it**: that account's login, scrape, follower check and search for candidate bloggers. Phones don't: they use their own connection.
- **If the proxy doesn't answer**, the account stops and tries again at the next round. It never uses your home connection instead.
- **If you leave the field empty**, the account uses the PC's connection.
- **The password** no longer appears on the page or in the logs after saving, but it stays readable in the files of the account's folder and in exported copies: don't give them to anyone.

If you have several support accounts, start with just one: **Test**, **Save**, then one round of scraping. If it goes well, move on to the others.

### The accounts

- **The main one**, with a well-kept profile: a photo, a clear biography, at least ten or so recent posts. PowerGram brings people to the door, but it's the profile that convinces them to come in.
- **One or more support accounts** that mean nothing to you and hold no important data or contacts. Don't create an account on the very day you want to use it.

### The ideas

Write down ten or so accounts in your field with an audience similar to yours. They'll be your first bloggers. Good ones are:

- **close to your topic**, and ideally to your language or area;
- **medium-sized**: a few thousand to a few tens of thousands of followers. The audience of huge ones is too generic;
- **active**, with recent posts that people like and comment on.

## 5. Installation

1. Download `PowerGram-<version>-setup.exe` from the [releases page](../../releases/latest) and open it. If Windows blocks it, read the [README](README.en.md#if-windows-blocks-the-file).
2. Choose the folder: `C:\PowerGram` is fine. Accounts and history will stay there, so avoid Downloads and OneDrive.
3. The guided setup opens.

<img src="immagini/en/installazione.png" alt="Installation window with the choice of folder" width="560">

PowerGram uses the language of Windows: Italian if Windows is in Italian, English otherwise. To change it later, open the gear at the bottom left, then **Language · Lingua**.

The guided setup shows its steps on the left. You can skip the phone ones and do them later.

<img src="immagini/en/setup-benvenuto.png" alt="First step of the guided setup" width="720">

### Connecting the phone

1. On the phone: **Settings → About phone**, tap **Build number** 7 times. This unlocks the Developer options.
2. **Settings → Developer options**: turn on **USB debugging**.
3. Plug in the cable.
4. On the phone tap **Allow**, and also **Always allow from this computer**.

<img src="immagini/en/setup-telefono.png" alt="The «Connect the phone» step" width="720">

PowerGram then checks the phone. If its language isn't English, it opens the right screen for changing it.

The green dots mean the phone is fine:

<img src="immagini/en/setup-controllo.png" alt="The «Checking the phone» step, all in order" width="720">

### Instagram on the phone

The tested version is **300.0.0.29.110**. The setup opens the download page, finds the downloaded file by itself and checks that it suits the phone. Download the **APK** file, not the «bundle».

<img src="immagini/en/setup-instagram.png" alt="The «Install Instagram» step, waiting for the downloaded file" width="720">

When it offers to **block automatic updates**, accept: with a different version PowerGram might no longer recognise the buttons. Only the Play Store is stopped, and you can turn it back on whenever you like.

Before logging in, **turn off the phone's Wi-Fi and turn on mobile data** ([why](#the-connection)), and always leave it that way.

Then open Instagram on the phone and **log in by hand with the main account**. Use it normally for a few hours before starting the bot.

### The first account

In the «Set up your account» step, write the username of the **main account** and choose **With a phone**. You'll add the support accounts later.

<img src="immagini/en/setup-account.png" alt="The «Set up your account» step" width="720">

> Don't have the phone with you? You can skip this step. Connect it later from the gear at the bottom left, **Connect a phone...**

### The trial

The first time it starts, PowerGram explains the free trial and what it sends to register the computer. Press **Continue**: the 10 trial days begin, and there's nothing to fill in. With **Not now** you can look around the program, but the bots don't start.

<img src="immagini/en/prova.png" alt="The window that starts the 10-day trial" width="400">

## 6. Finding your way around

The bar on the left has two groups of items.

This is the main window, with one main account and two support accounts:

![The Overview: three accounts, two working and one paused](immagini/en/panoramica.png)

Each card shows today's numbers (follows, unfollows, likes, people found), what the account is doing and how long until the next round. At the bottom are **Start**, the red square to stop, Restart and the **☰** button that opens the history.

**For all accounts:**

| Item | What it's for |
|---|---|
| **Overview** | One card per account: what it's doing, next session, Start and Stop |
| **General statistics** | The activity of all the accounts added together |
| **Shared bloggers** | The list of bloggers used by the support accounts, with the yield of each |
| **Candidate bloggers** | The new bloggers suggested |
| **Licence** | Trial, expiry and renewal |

**For the selected account:**

| Item | What it's for |
|---|---|
| **Status** | Numbers of the last 24 hours, phone and work plan |
| **Sessions** | When it works and what it does: **this is the most important page** |
| **Rounds** | The list of all the rounds done |
| **Statistics** | Growth and yield of the sources |
| **Settings** | Three tabs: **Pace** (how hard it pushes), **Filters** (who is worth interacting with) and **General** (phone, speed and more) |

The **Overview** always stays in the main window; every other item opens in a window of its own.

The gear at the bottom holds the rest: adding, exporting and importing accounts, connecting phones, seeing PowerGram from your phone (**Linked apps...**, [chapter 13](#powergram-on-your-phone)), changing the language.

### Simple view and Advanced mode

At the bottom left is the **Advanced mode** switch. When it's off, PowerGram asks you only for what you alone can know: hours, sources, filters and whitelist. The numbers of follows, likes, unfollows and searches are set by the **Pace**.

When it's on, it shows every value, one by one. **To follow this guide, leave it off**: where it's needed, the guide says so.

**Remember to press Save** on every page you change.

### The three key words

- **Session**: a time window, for example from 10.00 to 13.00, on certain days of the week.
- **Operation**: what is done in a session. It can be *Engagement*, *Unfollow*, *Scrape* or *Follower check*.
- **Round**: all the session's operations run once. Then there's a pause and it starts again, as long as the time window is open.

## 7. The main account

Select it in the bar on the left and follow the steps in order.

### Step 1: start from a clean slate

The guided setup creates two sessions, «Follow 1» and «Follow 2», which have no sources yet: until you give them some, they do nothing. To follow this guide, it's simpler to delete them in **Sessions** and create your own shortly.

### Step 2: the filters

The filters decide who gets considered. A sensible starting point:

| Filter | Starting value | Why |
|---|---|---|
| Skip private profiles | on | You can't see their posts or like them |
| Skip those you already follow / who already follow you | on | There's no need with them |
| Skip business profiles | on | You're usually looking for people, not shops |
| Followers | from 50 to 2500 | Ordinary people follow back more often than big profiles |
| Following | from 50 to 2500 | Someone who follows thousands of accounts notices no one |
| Minimum posts | 3 | An empty profile is often fake |
| Words to avoid | your own | For example off-topic terms or spam |
| Accepted languages | off, or yours if it matters | It can get short biographies wrong |

Open **Settings → Filters**. The items are in two tabs, **Whom to skip** and **Numbers**; words and languages are in **Biography**.

![Filters, Whom to skip tab](immagini/en/filtri.png)

![Filters, Numbers tab](immagini/en/filtri-numeri.png)

The filters on required words and languages also rule out anyone with an **empty biography**. The more filters are on, the fewer people you find: start with a few and tighten later.

The filters apply only to finding people, **not to unfollowing**.

### Step 3: the pace

In **Settings → Pace**, choose how hard the bot should push. There are three:

| Pace | Follows per day, about | Unfollows per day, about | For whom |
|---|---|---|---|
| **Gentle** | 12-16 | 12-20 | New or small accounts, the first weeks, after a block |
| **Normal** | 20-28 | 24-32 | Accounts with a few months of history |
| **Fast** | 36-44 | 40-48 | Old accounts, already broken in |

A new account starts on **Gentle** by itself: leave it like that for now, even if your account is older and the page recommends «Normal». First see how it works, then speed up.

![The Pace page: Gentle is in use](immagini/en/andatura.png)

Useful to know:

- **PowerGram divides the day's work among the rounds** of your sessions. If you change the hours, it recalculates everything by itself: that's why the numbers on the page may differ a little from the table.
- **The numbers vary slightly from one account to another**, so two accounts on the same pace don't behave identically.
- **With all three**, the bot stops if Instagram signals a block and respects your filters.
- Unfollows are calculated to at least cover the follows, so the number of accounts you follow doesn't grow.
- If you say when the Instagram account was opened, the page suggests where to start.

To change pace, press the card you want, then the **Use...** button. PowerGram first shows you what would change. Sources, filters, whitelist and hours aren't touched.

### Step 4: the engagement session

In **Sessions** press **+ New session**:

| Field | Example |
|---|---|
| Name | Morning |
| Time window | from 10.00 to 13.00 |
| Days | all |
| Repetition | on, with a pause of 50-70 minutes |
| Random variation | 10-15 minutes |
| Operations | **+ Engagement** |

![The «Morning» session filled in](immagini/en/sessione.png)

Press **Settings** next to the operation. At the top, the light-blue line says how much it will do each round at your pace. All you need to say is **where it takes the people from**: press **+ Add a source** and choose one of these:

- **Followers of these accounts**: the simplest. Write the bloggers you prepared.
- **Who likes the posts of these accounts**: fewer people, but more active ones.
- **Accounts listed in a .txt file**: you'll use it with the support accounts ([chapter 10](#10-giving-the-main-account-the-people-found)).

There are also sources for hashtags and places, useful for local businesses. If you add many sources, each round uses some of them, picked at random.

![The operation's sources, with four bloggers](immagini/en/interazione-sorgenti.png)

Automatic comments and messages start with a probability of zero, so none are sent. To be safe, also untick **Comments** and **Messages** at the top, as in the picture. I recommend leaving them off: they are what annoys people most. If you do turn them on, first write the texts in the `comments_list.txt` and `pm_list.txt` files in the account's folder: they start out empty.

Save, go back and create a second session, for example **Afternoon, 17.00-20.00**.

### Step 5: the unfollow session

If you only ever follow, after a few months you follow thousands of people: the profile loses credibility and you get close to the maximum Instagram allows. The goal is to keep **the number of accounts you follow stable**: about as many unfollows as follows, or slightly more.

Create a session, for example **Evening, 21.00-23.00**, with the **+ Unfollow** operation. The pace decides how many to unfollow and after how many days. The bot unfollows **only those it followed itself**, never those you followed by hand, and waits 10-12 days to give them time to follow back.

In the first few days it won't find anyone: that's normal, the wait isn't over yet.

### Step 6: the whitelist

Press **Settings** next to the Unfollow operation and write the accounts you never want to stop following: friends, customers, people you work with. One per line, then **Save**.

![The whitelist with four protected accounts](immagini/en/whitelist.png)

There is a single whitelist for the whole account: it applies in every session that does Unfollow.

> Two sessions on the same phone can't overlap. If they do, PowerGram tells you when you save.

In the end the **Sessions** page shows the week with the three time windows:

![The Sessions page with Morning, Afternoon and Evening](immagini/en/sessioni.png)

### Step 7: the first run

On the **Status** page check that the phone answers, then press **Start plan**. Outside the time windows it waits; inside one it starts right away.

![The Status page with the plan running and the phone connected](immagini/en/stato.png)

**Stay and watch the whole first round.** You'll see the phone move by itself. If it opens off-topic profiles, adjust the filters and sources before leaving it to work alone.

While the bot is working, don't use that phone.

### For experts: deciding the numbers one by one

In **Advanced mode** each operation also shows its other tabs: **Pace** and **Limits** for engagement, **What to do** and **Limits** for unfollow. The limits apply to each round, not to the whole day.

![Limits tab of the engagement operation, in Advanced mode](immagini/en/limiti-avanzata.png)

As soon as you change by hand one of the values set by the pace, the account becomes **«Custom»**: from then on PowerGram no longer touches your numbers, even if you change the sessions. To go back, just choose a pace again.

- Some unfollows that differ from the normal one are in **What to do**: **Unfollow those who don't follow you, among those the bot followed** removes only those who didn't follow back. Use only one of these items at a time, and avoid **Unfollow anyone**: it can also remove people you chose yourself, except those in the whitelist.
- The Pace page also shows **Aggressive** and **Alien**. They go 5 times faster and carry on even if Instagram signals a block; Alien ignores the filters too. Not recommended.

## 8. Support accounts

### Why use them

Finding the right people means opening hundreds of profiles and discarding most of them. It's the most conspicuous activity, so it's better if the main account doesn't do it.

A support account reads the bloggers' followers, checks each profile against the filters and writes the good ones to a list. This search is called a **scrape**. It doesn't like anything or follow anyone. The main account receives people who have already been selected and touches far fewer useless profiles.

**How many?** Start with one. Two or three make the search quicker and, if one gets restricted, the others carry on. They share the memory of the profiles already seen, so they don't do the same work twice.

### Via API or with a phone

| | Via API, without a phone | With an Android phone |
|---|---|---|
| **What you need** | Just the PC, plus Chrome or Edge for the login | A phone, preferably not the main account's |
| **Convenience** | Very high: it can work while the phone is busy | Its time windows can't overlap those of other accounts on the same phone |
| **Sources** | Only the bloggers' followers | Likes, hashtags and places too |
| **Risk** | **Higher**: it doesn't go through the official app | Lower, but it's still intense activity |

«Via API» means that PowerGram talks directly to Instagram, without a screen or a phone. The advantages of the real phone described in chapter 2 don't apply here: PowerGram imitates normal use with pauses and by opening the feed, but the account should be considered **expendable**.

To begin with, I recommend the API with an account you don't care about.

For the connection the rule is always the same: **4G or 5G proxy** via API, **mobile data** with a phone ([chapter 4](#the-connection)).

### Creating a support account via API

1. Press **+ Add account** in the bar on the left.
2. Write the support account's username.
3. Under «How it works» choose **Via API, without a phone**.
4. In **Copy the settings from** choose the main account: that way it uses the same filters and the same pace. Don't copy the sessions.
5. Press **Create account**.

<img src="immagini/en/nuovo-account.png" alt="New account via API" width="380">

**During the search, the support account's filters apply**; when the main account then opens the profiles found, it applies its own too. Keep them the same: if you change one, update the other.

### The scrape session

1. With the support account selected, open **Sessions** and press **+ New session**.
2. Time window, for example, **09.00-20.00**, with repetition on and a pause of 50-70 minutes. Via API it can coincide with the main account's time windows.
3. Add the **+ Scrape** operation and press **Save**.

Nothing else is needed. The support account's pace decides how many people to look for: with **Gentle** up to about 80 a day, with **Normal** 120, with **Fast** 160. The sources can be left empty if you use the **Shared bloggers** list ([chapter 9](#9-shared-bloggers)).

![The Scrape operation: it uses the Shared bloggers list](immagini/en/scrape-operazione.png)

The people found end up in the `scraped.txt` file in the support account's folder, which is already set.

### The login

The **Sessions** page now shows the **Scraper login** box. First of all write this account's 4G or 5G **Proxy** ([how to write it](#the-connection)), press **Test** and then **Save**: that way the account logs in and works from the same connection.

Then press **Log in**: Chrome (or Edge) opens on the Instagram page. Log in **with the support account**, not the main one. The browser closes by itself when it's done.

![Sessions page of a support account: login to do, and pauses](immagini/en/login-scraper.png)

PowerGram doesn't see the password. It does save the login session in the account's folder, though: **don't give that folder to anyone**, because it lets them into the account.

### The pauses

Also in **Sessions** you'll find the **Scraper pauses**. The default ones are a good start:

| Pause | Default value |
|---|---|
| Between one profile and the next | 12-28 seconds |
| Long pause | 2-5 minutes every 12-20 profiles |
| Between the pages of the follower list | 2-5 seconds |

Shortening them finds more people and loses the account sooner. If you're in a hurry, it's better to add a second support account.

### With an Android phone

Create the account choosing **With a phone**, pick the phone and log in by hand in the Instagram app with that account, with Wi-Fi off and mobile data on. If it's the same phone as the main account's, PowerGram switches from one profile to the other inside the app, but the time windows must be different.

In the program you'll also find **iPhone** as an option for scraping. It needs a separate preparation, not included in this download.

## 9. Shared bloggers

This is the list of accounts whose followers the support accounts read. **The quality of this list decides the quality of your new followers.**

### How it works

- There is a single list: it applies to **all** the support accounts, in place of their own «Followers of these accounts» sources.
- If it's empty, each support account uses its own.
- The main account doesn't use it directly: it receives the profiles found.

### Filling it

Open **Shared bloggers**, write one username per line in the **Shared list** and press **Save**. Start with 10-20 bloggers. If you had already written them in the scrape operations, **Take from the accounts' lists** gathers them for you. Changes apply from the next round.

![Shared bloggers: the list on the left, the yield on the right](immagini/en/blogger-condivisi.png)

### Understanding how much they yield

The **How they yield** table shows each blogger's results:

| Column | Meaning |
|---|---|
| **Looked at** | How many of its followers have been checked |
| **Found** | How many passed the filters |
| **Yield** | Found out of looked at, as a percentage |
| **Verdict** | The yield compared with the average of all the bloggers read so far |
| **Private, Few posts, Followers, Following, Others** | Why the rest were discarded |
| **List** | Whether the blogger is «resting» |

The verdicts:

| Verdict | When | What to do |
|---|---|---|
| **Excellent** | yield at least 25% above the average | Keep it and look for similar ones |
| **Average** | yield around the average | Keep it |
| **To replace** | yield more than 25% below the average | Remove it and put in another, or give it another chance |
| **Little data** | fewer than 30 followers looked at (100 if it's on trial or has been given another chance) | Wait |

A high yield says that the audience passes **your filters**, not that it will follow you. For that, look at the follow-back ([chapter 14](#14-reading-the-results-and-improving)).

### The reading order: the tiers

Support accounts don't read the list from top to bottom, but by **tiers**:

1. **First**: the *Excellent* ones and those with *Little data*. The former because they yield, the latter to find out soon what they're worth.
2. **Second**: the *Average* ones.
3. **Third**: those *To replace*, only when the others aren't enough.

Within each tier the order is random, so that several support accounts don't all end up on the same blogger.

### Resting bloggers

If a support account reaches the end of a blogger's list and finds only people already seen, that blogger goes to **resting** for 3 days, only for that account. In the meantime new followers arrive. If you see many resting, the list is too short: add bloggers.

### Maintenance

Once a week, select the ones **To replace**, press **Remove the selected ones from the list**, write in the substitutes and press **Save**. The average takes the removed bloggers into account too, so removing the worst ones doesn't penalise the others.

### Giving another chance

Sometimes a blogger ends up among those **To replace** because of a single unlucky reading. Select it and press **Give another chance**: the verdict starts again from zero, the blogger goes back among the first to be read and is judged again after **100 followers looked at**.

Next to the name you see which trial it's on and how much it yielded before, for example «#2 (was 20%)», meaning second trial. The people already found stay, and no profile is reopened. If it ends up among those to replace again, remove it.

## 10. Giving the main account the people found

The support accounts fill a list; now the main account has to use it.

1. Select the **main account** and open **Sessions**.
2. Open the engagement session, then the operation's **Settings**.
3. Press **+ Add a source → Accounts listed in a .txt file**.
4. Press **Choose .txt file...** and choose `scraped.txt` in the support account's folder, inside `accounts` in the PowerGram folder. The file is created with the first profile found.
5. The number after the file name says how many people to take each round, for example `10-20`.
6. With several support accounts, add each one's file.
7. Remove the «Followers of these accounts» source: the others do the searching now.
8. Save.

Anyone already contacted is removed from the file automatically.

In the end the sources look like this:

![The «Accounts listed in a .txt file» source with the files of two support accounts](immagini/en/lista-trovati.png)

**Don't move to a faster pace** just because the list is long.

### The reserve file

In **When a file empties, refill it from** you can name other files: when the first isn't enough, PowerGram moves the people from the reserve into it. It's handy for keeping one main list and using the support accounts' files as a stock.

### Keeping the balance

The main account's **Statistics** page shows the **Stock to work**: how many people come in each day, how many go out and how many days it will last.

- **Falling stock**: add bloggers, or a support account.
- **Huge stock**: cut the support accounts' hours, or choose a slower pace for them. They're working, and taking risks, for nothing.

![The stock to work and the reasons for the discards](immagini/en/statistiche-scorta.png)

## 11. Follower check

**It's optional.** Once a day a support account looks at **who has started following the main account**. It does two things:

- it tells you **which sources bring people who follow back**, on the Statistics page;
- right after that, it looks for new bloggers ([chapter 12](#12-candidate-bloggers)).

**If you don't turn it on**, everything else works just the same. You do lose the follow-back figure, meaning you don't know which bloggers bring people who really follow you, and the automatic search for candidates: you'll have to find new bloggers by hand.

The main account does nothing: it's always the support account that does the reading, via API.

### Turning it on

1. Choose a support account **with the API login already done**. Ideally, use an account for this alone: if it gets restricted, the search for people carries on.
2. In **Sessions** create a session, for example from 10.00 to 14.00, with the **+ Follower check** operation. Or add it after the *Scrape* in a session you already have.
3. In the operation's **Settings** choose the main account.
4. Save and start the plan.

A session that does the scrape first and then the check:

![Session with Scrape and Follower check](immagini/en/sessione-supporto.png)

Choosing the main account:

<img src="immagini/en/controllo-follower.png" alt="Choice of the accounts to check" width="400">

### What to expect

- The check is done **only once a day**: if it has already been done, it's skipped.
- It goes slowly on purpose: at most about 100 names a day per account. If you already have many followers, the less recent ones are read a few at a time over the following days.
- The main account's profile must be **public**.
- To get useful follow-back data, wait at least a couple of weeks.

## 12. Candidate bloggers

Finding new bloggers by hand is the most boring part. This page does it starting from the ones that already work, with the **similar profiles** that Instagram itself suggests.

### How a candidate comes about

The account with the **Follower check** ([chapter 11](#11-follower-check)) takes care of it, once a day, right after the check:

1. **It starts from the seeds**: the main account and the shared bloggers that aren't to be replaced. It explores some of them each day.
2. **It gathers the similar profiles** suggested for each one. A profile suggested by many seeds is closer to your niche.
3. **It checks the candidates**, at most 12 new ones a day.
4. **It looks more closely at the suitable ones**, at most 8 a day: it reads one page of their followers to see how many are private and how many already known.
5. **It gives a score** and shows the best 20: the **finalists**.

It takes a few days to see the first finalists.

![Candidate bloggers: theme words, follower range and finalists](immagini/en/blogger-candidati.png)

### First thing: the theme words

At the top of the page, in **Theme words**, write the words found in the profiles of your field, separated by commas, and press **Apply**. For example, for cooking: `cook, recip, food, "chef"`.

- The program looks for them in the profile's name, biography and category. One is enough.
- The beginning of the word is enough: `recip` finds «recipe» and «recipes».
- Words of up to 3 letters, and those in quotation marks, only count as whole words: `"chef"` doesn't find «chefs».
- If your audience speaks more than one language, add the words in the other languages too.
- If you leave it empty, the theme doesn't count and profiles of every kind get through.

You can change them whenever you like: the candidates already checked are reassessed at once.

### When a candidate is «Suitable»

- public profile and **on theme**, according to your words;
- number of followers within the range you set, from 3,000 to 80,000 if you don't change it;
- at least 50 posts, the last one no more than 15 days old;
- active audience: average likes and comments equal to at least 0.5% of the followers;
- no more than 40% of its followers private.

The range is changed at the top of the page, in **Candidate's followers: from ... to ...**. If your field is small, lower the minimum.

With **Show all** you also see the excluded ones, with the reason. If you find the right kind of profiles among the «off topic» ones, a word is missing: add it.

### Reading the table

| Column | Meaning |
|---|---|
| **Score** | From 0 to 100: how many of its followers are public and new to you. «—» means it hasn't been looked at closely yet |
| **Suggested by** | How many seeds suggest it: the more, the better |
| **Growth** | How much it's growing, measured between two checks at least 7 days apart |
| **Engagement** | How much its audience takes part |

### Deciding

- **Put on trial** adds it to the Shared bloggers. The support accounts read it from the next round, among the first.
- **Discard** removes it from the suggestions.
- **Bring back among the new ones** undoes a discard.

The trial lasts until **100 followers have been looked at**. In the meantime it's marked «on trial» in «Shared bloggers». At the end look at the verdict: if it's *Excellent* or *Average* leave it, otherwise remove it.

Put only a few on trial at a time, from 3 to 5, so you can tell which ones work.

### The yellow notice

If a follower list turns out empty, PowerGram stops reading the others for that day and shows a notice: it may be a limit set by Instagram. **The cautious choice is to do nothing** and wait until the next day. The **Read anyway** button exists, but insisting can make the block worse.

## 13. Everyday use

### Starting and stopping

From the **Overview** you can start each account with its own button, or all of them together with **Start all**. From then on PowerGram follows the hours by itself.

- **Restart** begins the round again from the top.
- **Stop** interrupts the plan.
- If you close PowerGram, the bots stop. When you reopen it, you can resume the plans that were active, with their pauses.

### PowerGram on your phone

With the **web app** you see the Overview from your phone or another computer, start and stop the accounts and get a notification when one stops because of a problem. The PC running PowerGram must stay on.

![The web app: connecting, Overview and confirmation of a command](immagini/en/app-telefono.png)

1. In PowerGram open the gear, then **Linked apps...**. Write the address `www.studwars.com` and press **Connect to the server**.
2. Scan the web app's QR code with the phone's camera.
3. **Install it.** On Android press **Install**. On iPhone follow the steps shown on the page, then open it from the new icon.
4. In PowerGram press **Show the code** and scan it **from the web app**, not with the phone's camera. It's valid for 5 minutes and only once.
5. In the web app press **Turn on** to receive notifications. On iPhone you need iOS 16.4 or later.

<img src="immagini/en/app-collegate.png" alt="The Linked apps window, with the web app's QR code" width="460">

On iPhone, this is how you add the web app to the Home Screen:

<img src="immagini/en/app-installa-iphone.png" alt="How to add the web app to the iPhone's Home Screen" width="300">

To start and stop the accounts from your phone, turn on **Allow starting and stopping the accounts from the app** in PowerGram. Whoever has a connected device can do it even when you're not at the PC: if you lose your phone, press **Disconnect** next to its name.

Notifications are turned on, turned off and tested from the web app's settings:

<img src="immagini/en/app-impostazioni.png" alt="The web app's settings, with the notifications" width="300">

On another computer, just open the web app's address in the browser, without installing anything. There you type the code by hand, with **Enter it manually**.

![The web app in the computer's browser](immagini/en/app-computer.png)

A browser you haven't used for 90 days has to be connected again.

### Seeing what it has done

The **☰** button on the account's card opens the **Activity** window: one line for each person, with what was done or the reason they were skipped. At the top you can filter by Follow, Unfollow, Found, Skipped and Warnings.

<img src="immagini/en/attivita.png" alt="The Activity window" width="620">

The account's **Rounds** page instead lists every round, with times, duration and results:

![The Rounds page](immagini/en/giri.png)

### Five minutes a day

1. Open the **Overview** and look for the **⚠** symbols.
2. Check the numbers of the last 24 hours.
3. Reply to real comments and messages: the bot can't do that for you.
4. **Post.** Without new content, whoever visits the profile has no reason to follow you.

### A quarter of an hour a week

1. **Shared bloggers**: remove the ones to replace.
2. **Candidate bloggers**: put a few on trial.
3. **Statistics**: check the stock, the growth and that the number of accounts you follow stays stable.

## 14. Reading the results and improving

The account's **Statistics** page shows the numbers for 24 hours, 7 days, 30 days or all time.

**Account growth** is the curve of your followers and of the accounts you follow. Look at the trend over several weeks: a single day says nothing.

![Statistics: the account's numbers and growth](immagini/en/statistiche.png)

**Follow-back**: of the people you followed, how many followed you in return. It's **the most important number**, and it needs the Follower check turned on. In the **Sources** table the **Follow-back** column shows it for each blogger. A blogger with an average yield but a good follow-back is worth more than an «Excellent» one whose audience never follows back.

![Follow-back and the table of sources](immagini/en/statistiche-ricambio.png)

| If you see that... | Try... |
|---|---|
| Few people follow back | Changing bloggers and tending to the profile: photo, biography, last 9 posts |
| Almost all profiles are discarded | Looking at the most frequent reason and loosening that filter |
| Many are discarded as «private» | Changing bloggers: it depends on their audience |
| The number of accounts you follow keeps growing | Checking that the unfollow session is active; if it's short, lengthening the time window |
| It does far less than the pace says | Adding sources: it's running out of people, not time |
| The pace has been stable for weeks, without warnings | Moving to the next pace, one at a time |

Change **one thing at a time** and wait a week. Otherwise you won't know what worked.

## 15. A plan for the first month

A cautious start for an account that is a few months old. If it's newer, stay longer on the first rows.

| Period | Main account | Support accounts |
|---|---|---|
| **Days 1-3** | Installation, filters and Gentle pace. Just one time window. Watch how it works | Use them by hand, like a person |
| **Days 4-7** | Two time windows | Create the first one, do the login, write 10-20 shared bloggers. A few hours a day |
| **Week 2** | Switch to the list of people found. Turn on the unfollow, with the whitelist | A longer time window. If you want, turn on the Follower check |
| **Week 3** | If there are no warnings, carry on like this | Remove the bloggers to replace. Try the first candidates |
| **Week 4** | Consider the Normal pace. Check that the number of accounts you follow stays stable | If the stock falls, add a second account |

The free trial lasts 10 days: to make the most of it, get the phone and the accounts ready first.

Don't expect thousands of followers in a month. The method works by accumulation, and the results depend above all on your content and on the choice of bloggers.

## 16. If something goes wrong

| Problem | What to do |
|---|---|
| **The phone doesn't answer** | Reconnect the cable, unlock the screen, accept USB debugging again. Try another cable or another port |
| **It stops on the first profile** | The phone isn't in English, or Instagram has been updated |
| **Instagram updated itself** | Reinstall the tested version from **Status → Install the apps...** and block the updates |
| **Locked screen warning** | Remove the unlock PIN and pattern, then press Restart |
| **It skips almost everyone** | Check the required words, the languages and the limits on followers |
| **Nothing starts** | See whether you're inside the time window, whether the plan has been started and whether the licence is valid |
| **«Waiting for the phone»** | Another account is using it: this one starts as soon as it's free |
| **The unfollow removes no one** | The waiting days aren't over yet |
| **The file of people found is empty** | Check that the support account has been started, with the login done and at least one blogger |
| **«Login needed»** | The support account's Sessions page, **Log in** |
| **«I can't reach Instagram through the account's proxy»** | The support account's Sessions page, **Test** next to the proxy: check the address, password and subscription |
| **⚠ Session suspended** | Read the reason on the card. Once the problem is solved, press Restart |

### If Instagram blocks you or asks for a verification

**On the main account:**

1. Press **Stop**.
2. Open Instagram by hand and complete the verification, if asked.
3. For 3-7 days use the account only by hand.
4. Start again with the **Gentle** pace and a single time window.
5. Never turn off block detection, and don't use Aggressive or Alien, just to «carry on anyway».

**On a support account:** stop it for a few days, then log in again. If it starts working again, lengthen the pauses. If it's lost, replace it: the people found and the shared bloggers stay, and the main account carries on with the stock.

### Asking for help

Press the gear and then **Show the technical detail** to see more information about what happened. Before sending files to anyone, remove names and personal data, and **never send the `accounts` folder**.

## 17. Licence, backups and updates

### The licence

- The trial lasts 10 days and is complete.
- To renew, open **Licence**, choose the duration and press **Renew**. PayPal opens: **write your customer code in the note** (`PG-` and four digits), because it's needed to recognise the payment.
- The licence is extended when the payment is confirmed, and the days you have left aren't lost.
- After it expires there are 3 days of grace. Then the bots don't start, but your data and settings stay yours and you can still view them.
- Without internet, PowerGram keeps working for up to 7 days from the last check, never past the expiry date.
- The licence is valid for one computer only.

![The Licence page during the trial](immagini/en/licenza.png)

### Backups and changing PC

Gear → **Export account folder...** creates a file with settings, whitelist and history. On the new PC use **Import account folder...** Make a copy every now and then, and keep it in a safe place: it can contain the login sessions and the proxy password.

### Updating

Download the new setup, close PowerGram, open the setup and choose the same folder. Accounts and history stay, and the previous version is kept in a folder next to it, with «-precedente» (Italian for «previous») in its name.

## 18. Glossary

| Term | Meaning |
|---|---|
| **API** | The channel through which a program talks directly to Instagram, without a screen |
| **Blogger** | An account whose followers interest you |
| **Candidate** | A possible new blogger |
| **Engagement** | Opening a profile and liking, following or watching the stories |
| **Filters** | The rules that decide who is suitable |
| **Follow-back** | How many of the people you follow follow you in return |
| **Follower check** | The optional check, once a day, of who has started following you |
| **Main account** | The one you want to grow |
| **Pace** | How hard the bot pushes: Gentle, Normal or Fast |
| **4G or 5G proxy** | A service that sends the PC's requests out through a mobile network |
| **Round** | All the operations of a session, run once |
| **Scrape** | The search for people done by the support accounts |
| **Session** | A time window with its operations |
| **Source** | Where the people are taken from |
| **Stock** | The people found and not yet contacted |
| **Support account** | A secondary account that looks for people and that you can afford to lose |
| **Whitelist** | Those who must never be unfollowed |
| **Yield** | How many of a blogger's followers pass the filters |

---

*PowerGram is not affiliated with Instagram or Meta. By using it you accept the [licence agreement](LICENSE).*
