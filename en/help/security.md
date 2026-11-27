# Security

Nogada handles your wallets' private keys. This page puts in one place how the keys and your data are protected and what the app connects to. What the app sends to our server is in the table on [Terms and privacy](terms-and-privacy.md#what-the-app-sends-to-our-server).

## Private keys

- Private keys stay on this PC. They are stored in a file encrypted with your Windows account, and transactions are signed on this PC.
- The app does not send private keys to our server. Before a crash report goes out, every long hex string that could be a key is taken out.
- The app never asks for or uses a recovery phrase (seed phrase).
- The encryption is tied to this Windows account on this PC. Copied to another PC or another Windows account, the files do not open. On the other hand, a program running under this Windows account can open them, so do not run programs you do not trust on the same PC.

## What is stored on this PC

| What | How it is stored |
|---|---|
| Wallets, accounts, RPCs, proxies, OpenSea API keys | Encrypted with your Windows account |
| Backup files (your own and automatic ones) | Encrypted with the password you set |
| Automatic backup password | Encrypted with your Windows account |
| Tasks, settings | Not encrypted |
| Logs (the `logs` folder) | Not encrypted. Wallet addresses and transaction hashes appear in them |
| Export Data CSV | Not encrypted. Private keys are written as plain text |

Before you give the PC to someone else, use [wipe all data](../app/backup-and-data.md#giving-a-pc-or-vps-to-someone-else). Uninstalling the app leaves the data on the disk.

## Updates

- Before installing a new version, the app checks three things: that the update list carries our signature, that the downloaded file's hash matches the signed list, and that the program file itself carries our signature.
- If any of them fails, nothing is installed.
- The public key that checks the signatures is built into the app, so it cannot be changed from outside.

## Checks on what comes from our server

- License check answers are signed by the server. The app trusts an answer only after checking the signature and the server time.
- Site rules, the IPFS gateway list and the chain list are used only after their signatures check out. A document older than the one in use is refused.

## Site login signatures

When the app logs in to a site added through site rules, or to UnVault, its signature has these limits.

- It signs only an Ethereum login message (Sign-In with Ethereum). It does not sign other kinds of requests, such as token approvals or permits.
- The site address, wallet address, chain and one-time number in the message must match what the app expects. If the message has expired or the number was already used, it does not sign.
- It does not sign hex data dressed up as text.

## What the app connects to directly

Besides our server, the app connects to these straight from this PC.

| Where | When, and what |
|---|---|
| Chain RPCs | Reads balances and sends transactions through the built-in public RPCs or the ones you add. |
| Flashbots and block builders | Sends transactions as bundles when **Flashbots** is on in a task. |
| OpenSea | The site and the API. Without an OpenSea API key of your own, some OpenSea requests, such as Market's, go through our server. |
| Mint sites | The ones your tasks use (UnVault, blever, Verse, Scatter, Transient and others). |
| Captcha solving services | When you have added a key and a captcha must be solved. It sends that key, the site's address and the captcha details, and for some tasks that site's cookies. |
| Etherscan, Sourcify | When reading a contract's ABI |
| IPFS and Arweave gateways | When reading NFT images and details |
| Discord, X, Gmail | When you use account features |

Telegram alerts do not connect to Telegram from the app. They go through our server.

## Staying safe

- Mint with dedicated wallets that hold little money, and move what you earn to a separate wallet. There is more under [Backup and data](../app/backup-and-data.md#staying-safe).
- No feature of the app sends your private keys to us. Anyone who asks for your private key or recovery phrase is not Nogada.
