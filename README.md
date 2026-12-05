# STRATUH Copier

[![version](https://img.shields.io/github/v/release/xAmped/Vest-Copier?style=flat-square&label=version&labelColor=0c0c0d&color=c8f542)](https://github.com/xAmped/Vest-Copier/releases/latest)
[![downloads](https://img.shields.io/github/downloads/xAmped/Vest-Copier/total?style=flat-square&label=downloads&labelColor=0c0c0d&color=c8f542)](https://github.com/xAmped/Vest-Copier/releases)
[![discord](https://img.shields.io/badge/discord-join-c8f542?style=flat-square&labelColor=0c0c0d)](https://discord.gg/Aa69y9KnM3)
[![price](https://img.shields.io/badge/price-free-c8f542?style=flat-square&labelColor=0c0c0d)](LICENSE)
[![website](https://img.shields.io/badge/website-stratuh.com-c8f542?style=flat-square&labelColor=0c0c0d)](https://stratuh.com)

A free trade copier for Vest. Trade one of your accounts and your other accounts take the same trade, live. It runs
inside the [Vest Markets](https://next.vestmarkets.com) page as a Tampermonkey userscript. Nothing leaves your
computer.

[![Watch the 5-minute video](https://i.ytimg.com/vi/2halihW34fc/maxresdefault.jpg)](https://youtu.be/2halihW34fc)

[![Install vest-copier.user.js](https://img.shields.io/badge/install-vest--copier.user.js-c8f542?style=for-the-badge&labelColor=0c0c0d)](https://github.com/xAmped/Vest-Copier/releases/latest/download/vest-copier.user.js)

<table>
  <tr>
    <th>Accounts</th><th>Trade</th><th>In a trade</th>
  </tr>
  <tr valign="top">
    <td><img src="docs/tutorial/img/accounts.png" alt="Accounts: copying the master to two followers, one line each" width="250"><br><sub>Who copies whom, in one sentence.</sub></td>
    <td><img src="docs/tutorial/img/trade.png" alt="Trade tab: a saved setup, quantity buttons, Buy and Sell" width="250"><br><sub>Points in, prices out.</sub></td>
    <td><img src="docs/tutorial/img/trade-in.png" alt="In a trade: the bracket drawn to scale, Add or reduce, BE and Flatten" width="250"><br><sub>Your bracket on one bar.</sub></td>
  </tr>
</table>

> [!WARNING]
> These are real orders on live accounts. While it's copying, whatever you do on the master happens on every
> follower, mistakes included. Start with the minimum size.

## Install

Use Chrome on a computer (Edge and Brave work the same; Firefox works but isn't tested as closely).

1. **Add Tampermonkey** from your browser's store:
   [Chrome / Brave](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) ·
   [Edge](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd) ·
   [Firefox](https://addons.mozilla.org/firefox/addon/tampermonkey/). Use these links, not download buttons elsewhere.
2. **Chrome, Edge or Brave:** open `chrome://extensions`, click **Details** under Tampermonkey and turn on **Allow
   User Scripts**. If that switch isn't there, use **Developer mode** (its switch sits in the page's top corner).
3. **Install the copier:** open
   **[vest-copier.user.js](https://github.com/xAmped/Vest-Copier/releases/latest/download/vest-copier.user.js)** and
   click **Install**.
4. **Open [Vest](https://next.vestmarkets.com)**, log in, and accept the risk notice in the panel.
5. **Pick a master and followers, then Turn on.** Trade the master as usual. **Turn off** stops; positions stay as
   they are.

Stuck? Watch the [video](https://youtu.be/2halihW34fc), read the [quick start](docs/Vest-Copier-Quick-Start.pdf), or
ask in the [Discord](https://discord.gg/Aa69y9KnM3).

## Using it

The copier sits in Vest's page: a bar in Vest's header (copying on or off, who copies to whom, today's P&L,
**Turn on / Turn off**, **Flatten all**, **Menu**) and an order panel in Vest's order card, with a switch back to
Vest's own form. Narrow window or another Vest page: it floats on the chart instead.

- **Sizing:** each follower sizes to its own account (Cap-to-fit); same-size accounts trade the same size. Strict 1:1
  is under Sizing in Accounts.
- **Trade:** saved setups, quantity buttons, Buy / Sell, limits and stop entries from the chart, your stop and targets
  drawn on the chart, BE and Flatten.
- **Flatten all** closes everything on every account at once, no confirmation.
- **Menu:** Accounts, P&L, Share and Claim, Settings, Support the copier, Appearance, Help, Report a problem.

Every button is in the [user guide](docs/USER-GUIDE.md).

## What it won't do

- Copy a trade you placed while it wasn't copying, or open a follower into a trade already running.
- Copy closes Vest makes by itself (a stop filling, a drawdown breach). The log says what happened, and a follower
  still in the trade gets a Flatten / Keep prompt.
- Move your stop or targets when you add or reduce.
- Keep a stop entry once its Vest tab is closed or reloaded.
- Let you change accounts or sizing while copying, or copy from two Vest tabs at once.

## My code

The copier is free. If you want to support it, use my code **AMPED** at Vest's checkout: you get a discount, I get a
commission. The copier asks right there: **Use**, **Always**, **Not now** or **Don't show again**. You don't have to,
and the copier works the same either way. To stop using it: **Stop always** on the checkout line, or **Settings ›
Support the copier**, where you can also set a custom code (another affiliate's, a friend's) to use instead.

## Help and updates

- **Something wrong?** **Menu › Report a problem** saves a report file and opens a pre-filled
  [GitHub issue](https://github.com/xAmped/Vest-Copier/issues). No login data in the file. Or ask in the
  [Discord](https://discord.gg/Aa69y9KnM3). Common fixes are in the [user guide](docs/USER-GUIDE.md).
- **Updates** show up in the panel: click **Install**, confirm in Tampermonkey, and Vest reloads. What changed:
  [changelog](CHANGELOG.md). What's next: [roadmap](ROADMAP.md).
- If a version has a problem, I can pause new trades for everyone until the fix ships. Exits keep copying and Flatten
  all always works.

## Privacy

It runs in your browser and uses the Vest session you're already logged into. Your orders go to Vest and nowhere else.
Outside Vest it only reads this repository (for updates and the pause switch), and fonts from jsDelivr when you open
Share. Nothing about you or your accounts is sent anywhere.

## Terms

Free to use on your own accounts and to share unchanged. Selling it, renaming it or releasing an edited copy isn't
allowed: [LICENSE](LICENSE). Using it means accepting the risk in [DISCLAIMER.md](DISCLAIMER.md). Independent project
by xAmped; Vest Markets has no part in it.
