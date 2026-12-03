# Checker

The Checker shows which of your wallets are on a drop's list (GTD, FCFS, allowlist) before the mint opens, phase by phase, and makes mint tasks for the wallets that are on it. It is in the menu under **Minting** and has two tabs: **Check** and **Saved list**.

## Checking a drop

1. Paste the drop or mint page link into **Drop Link**. The line under the field shows the platform it found.
2. Pick the wallet groups in **Select wallet group(s)**.
3. Press **Check**. Results come in wallet by wallet. While it runs, the button becomes **Stop**.

It checks OpenSea, Transient, Blever, Scatter and Verse links, and sites the Nogada operator added a site checker for.

OpenSea needs no API key here: each wallet signs in to OpenSea and asks for itself. OpenSea limits how often one internet address may ask, so without proxies 100 wallets take about 5 minutes. To go faster, turn on **Use proxies in the Checker** in Settings > Fire Engine > **Checker Proxies** and pick a proxy group.

## Reading the results

| Part | Meaning |
|---|---|
| Phase buttons | The drop's phases. The number at the end is how many of your wallets are on that phase's list. A number like /2 after the name means up to 2 per wallet. Click one to choose it. |
| Wallet row | The wallet's phases. A check mark means the wallet is on the list, and the number next to it is how many it can mint. |
| Eligible only | Shows only the wallets that are on a list. |
| Save Whitelist | Saves the eligible wallets to **Saved list**. |

A public phase has no list, so it cannot be chosen here.

## After choosing a phase

The buttons at the bottom act on the wallets that are on the chosen phase's list.

| Button | What it does |
|---|---|
| Create Tasks | Opens Tasks with the phase and these wallets filled in. |
| Fund Wallets | Sends funds to these wallets. |
| Copy Address | Copies their addresses. |
| Export Keys | Copies their private keys (**Copy Name,Keys** or **Copy Keys**). Anyone who has a private key can take everything in that wallet, so never give it to anyone. |

## Saved list

The left side lists the drops you saved. The right side shows the one you opened: its phases, the eligible wallets and the same buttons.

- **Search Projects** finds a drop by name.
- **Add entry** adds a drop by hand: project name, links, mint date, amount per wallet, chain and wallets.
- Tick several entries to delete them at once.
