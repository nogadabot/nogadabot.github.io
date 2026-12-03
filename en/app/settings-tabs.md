# Settings

**Settings** has five tabs along the top.

| Tab | Holds |
|---|---|
| General | Language, updates, Telegram connection, Telegram notices, crash reports, Backup & Restore, data export, application logs, help & contact, log out, wipe all data |
| Integrations | Captcha solver keys, Market Hub, PnL Alchemy URLs, Etherscan API key, Discord webhook, capture browser extension |
| Fire Engine | Task defaults, OpenSea Early Start, NFT Buying, Broadcast, Flashbots, chains |
| Quick Task Settings | Quick task wallets and RPCs per chain |
| Key Templates | Answer templates for social tasks |

Below, the settings are grouped by what you want to change rather than by tab. Each heading names the tab it is on.

## How tasks fire (Fire Engine)

![Settings Fire Engine](../images/settings-fire.png)

### Defaults for new tasks

The **Tasks** card holds values new tasks start with. A value set on a task itself wins.

- **Default Delay**: the delay (ms) a new task gets.
- **Auto Tip Multiplier**: on tasks whose priority fee is auto, the RPC's suggested fee is multiplied by this. 1x suits normal transactions and 3 to 5x contested mints; the result never goes below 0.1 gwei.
- **Spam Guardrail**: how long (seconds) Spam may run at most. Empty means no such cap.
- **Market fee for NFT & Funds**: when on, NFT sends and fund moves pay exactly the fees the RPC suggests.

### Sending to several RPCs

The **Broadcast** card has **Multi-RPC broadcast** and **Multi-RPC broadcast for Spam**. What they change is in [RPCs and chains](../prepare/rpc-and-chains.md).

### Flashbots

App-wide values for Ethereum tasks with Flashbots on.

- **Bundle Window**: how many consecutive blocks are prepared ahead (at least 10). Flashbots Spam keeps that many covered, pushing the far end out at each new block.
- **Priority Fee**, **Max Fee**: used when the task's own fees are auto.
- **Reputation key**: a key that only identifies you to builders, so they can keep track of how your bundles get included. It holds no money and never shows on chain. **Reset** makes a new key and throws the built-up reputation away.
- **Builders**: which builders get the bundles.

### OpenSea Early Start

On by default. On or off, tasks for OpenSea allowlist stages (GTD, FCFS) ask for mint data several times around the start time and use the first answer.

When on, requests over API keys start earlier, up to 1 second before the start time while the keys have quota for it. That helps when this PC's clock is slow and uses more of the key. Without Developer keys, Normal Mode and Anonymous Mode are the same on or off. No transaction leaves early.

### Chains

The chain list at the bottom hides chains you do not use, swaps the public fallback RPC, sets a minimum tip per chain and adds custom chains. → [RPCs and chains](../prepare/rpc-and-chains.md)

## Quick tasks (Quick Task Settings)

What the lightning button on Tasks uses.

- **Quick Task Wallets**: the wallets quick tasks use. Pick none and the lightning button stays off.
- **Quick Task RPCs (per chain)**: open a chain's row and pin RPCs. For a chain with nothing pinned, quick tasks take every RPC saved for that chain; with none saved, the public default.

## Other services (Integrations)

- **Market Hub**: whether the app is connected to the Nogada server that supplies market and NFT prices. It needs no OpenSea key. Listing, making offers and accepting them do not pass through this server; they use your own OpenSea API key.
- **Discord Webhook**: posts a short note to a Discord channel each time a task succeeds or fails. Paste a URL made in the channel's settings → Integrations → Webhooks; the test button sends one sample success and one sample failure.
- **PnL Alchemy URLs**: one Alchemy URL per chain. Empty falls back to the Alchemy address saved in RPC. **Test** checks what you typed (or the saved URL when empty) without saving.
- **Etherscan API Key**: used for things like reading contract ABIs. It works on a shared key when empty; your own key gets higher limits on Etherscan-family chains.
- **Captcha Solver API Keys**: CapMonster, CapSolver and 2captcha fields. When UnVault asks for its browser check, the app uses the first saved key in the order CapSolver, 2Captcha, CapMonster. The AnySolver field is gone.
- **Nogada Capture Browser Extension**: a separate add-on for Chrome or Edge. On supported explorers it picks up a transaction and opens a task window in the app with it filled in. Get it with **Download Extension**, unzip it, turn on Developer mode at `chrome://extensions`, and add the folder with **Load unpacked**. If the browser button gets no reaction from the app, click **Re-register protocol handler**.

## Buying in the Viewer (Fire Engine)

- **NFT Buying**: the **Buy Wallet** and **Buy Max Fee** for the Viewer's bulk buy. Without a buy wallet, the Viewer cannot buy. → [The NFT menu](../after/nft-menu.md)

## Language and updates (General)

![Settings General](../images/settings-general.png)

- **Language**: English, 한국어, 简体中文, saved on this PC.
- **Updates**: the version you have and **Check for Update**. **Force update on startup** decides what happens when a new version is out: on, it is installed at launch; off, an **Update Now** notice lets you pick the moment. Only releases signed by Nogada are accepted. While a new version downloads, a window at the bottom right shows how much has arrived (% and MB), and **What's new** opens the new version's notes. When the download is done it turns to installing; if it fails, it says why.
- **Market Telegram connection**: the card right under Updates. All the app's alerts come through this connection: market alerts, mint results, reveal watch, task start reminders, the weekly report, the license end notice and a task's site step notices. The app decides when to send all of them, so they come only while the app is open, and nothing comes while it is closed. Next to the card's title you see **Connected** or **Not connected**. Click **Generate connection code** and a command appears; send it to the bot chat signed in with the same license as the app and it connects. The code expires after 5 minutes; after that, make the code again. After it is connected, **Disconnect Market alerts** ends it; to connect again, make a new code and send it. It is the same card as the connection card in Market's Alert Center. → [Market](../after/market.md#alert-center)
- **Telegram notices**: under the connection card you pick which notices go to Telegram. All are on at first. Market alerts are not here: each alert has its own switch.
  - **Mint results**: **Succeeded and failed**, **Succeeded only** or **Off**. A task group's results come as one message.
  - **Task start reminder**: once, when the scheduled start of a task group you started is less than 10 minutes away.
  - **Reveal watch**: when the viewer's reveal watch sees the reveal.
  - **Site steps of a task**, **License end notice**: each has its own switch too.
  - **Weekly report**: the week's mint results, once a week. If the app was closed then, it goes at the next start.
- **App crash reports**: with **Send crash reports** on, when the app closes unexpectedly, what it left is sent once at the next start. Keys, addresses, e-mails and your Windows name are taken out. It is on at first.
- **Help & Contact**: **Announcement channel** opens the Telegram announcement channel @NOGADABOT. **User Guide** and **Terms & Privacy** open this guide's pages. Below them are the operator's handles: Telegram and X open in the browser, Discord copies the handle. → [Asking for help](../help/when-stuck.md#asking-for-help)

The rest of the General tab (**Backup & Restore**, **Export Data**, **Application Logs**, **Log Out**, **Wipe All Data**) is in [Backup and data](backup-and-data.md).

## Key Templates

Answer sets that go into a social task's text fields as `{name}`. → [Accounts and social tasks](../social/accounts-and-social.md)
