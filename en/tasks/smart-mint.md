# Smart Mint

Smart Mint makes a mint task from a single link. The app finds the mint contract, the data to call, the price and the phases; you only choose wallets and a launch method. You start the task afterwards from **Tasks**.

The screen shows one step at a time as four tabs (**Project confirmation**, **Phase selection**, **Execution settings**, **Final review**). Until a lookup is done only the first tab works; when it is done, the screen moves on to the **Phase selection** tab. After that you can click the tabs to go back and forth.

## 1. Project confirmation

![Smart Mint project confirmation](../images/smart-mint-link.png)

Put one of these into **Paste a mint link, contract address or transaction hash**:

- the project's mint page, a launchpad link or a marketplace link
- the contract address or the contract's explorer link
- the hash or explorer link of a transaction where someone minted that drop

Pick the **Chain** yourself. The same address can exist on several chains, so the app never switches it on its own.

If you have the allowlist file, add it under **Allowlist file (optional)**. It takes CSV or OpenZeppelin JSON up to 4 MiB and is checked against the Merkle root on chain now.

Click **Resolve mint route**, or press Enter in the field, and **Resolving…** shows while it looks the drop up. If several contracts match the link, it asks which one to look up. If you pasted a transaction hash, a field appears to pick the wallets to check against that transaction.

With a Verse series, MintBay mint or Ronin Market launchpad link, **Set up in the task editor** shows next to **Resolve mint route**. It opens the task editor with that link and the wallet group, wallets (all of the group when none is ticked) and proxy group picked here. The task editor sets that drop up with its own fields. → [Creating a task by hand](task-form.md)

## 2. Phase selection

![Smart Mint phase selection](../images/smart-mint-result.png)

You see the project's name and platform, the mint function, the supply and the list of phases. Each phase shows its price (**free** when free), the per-wallet limit and the time. Click the phase you want to mint.

For an UnVault drop with a schedule, like DeBugz, every phase is listed with its time, the ones that are over included. The task is made with the start time of the phase you pick. If you pick a phase that is over, it mints the phase UnVault has open at that time.

You may see:

- **A warning that the source is unverified**: the contract code is not publicly verified, so the app cannot read what it does. You can still mint, but check that the project is one you trust.
- **The mint price could not be read**: enter the mint price per token and click **Look up with this price**. The same field appears when the price it read is only a reference. A price you enter is used as is until the task fires.
- **Native fee**: when a fee paid next to the token price cannot be confirmed, you are asked for the fee per token. Enter 0 if there is none.
- **The sale is not open yet**: before it opens, the chain will not confirm the mint call. The app looks it up again on its own and fills it in after opening.
- ERC-1155 drops have a **Token ID** field. Empty uses the link's ID. 0 is a real ID.

## 3. Execution settings

![Execution settings](../images/smart-mint-settings.png)

| Field | What you set |
|---|---|
| Wallet group | The wallet group to mint with. |
| Quantity per wallet | How many each wallet mints. If the drop has a per-wallet limit, it shows too. |
| Wallets for this task | Tick the wallets in the group to use. Each wallet's balance and check result (for example, simulation passed) shows next to it. |
| Gas | Gas limit, max fee, priority fee. See "The gas fields" below. |
| Estimated total | Transaction value plus estimated gas for all ticked wallets. The real gas is set when it fires. |
| Launch method | See the table below. |
| Mode | Only for OpenSea drops. See "Mode for OpenSea drops" below. |
| Proxy group | Shows only when you have made at least one proxy group. Signed mint data requests go through that group's proxies (up to 20 wallets per IP), and this PC asks directly only when every proxy fails. Transactions always go from this PC. The default is **No proxy (direct)**. |

### The gas fields

- With **Instant ×1** and **Spam (repeated)** the heading says **Gas (required)**. The gas limit, max fee and priority fee must all be numbers before the task can be made.
- With **Safe (simulate first)** it becomes **Gas (blank = auto)**. Empty lets the app decide; a value is used as entered.

### Launch method

| Method | What it does |
|---|---|
| Instant ×1 | When the task starts, each wallet sends its prepared transaction once. |
| Spam (repeated) | Keeps sending at the set interval. It stops when it reaches a limit (such as the end of the time range or the Spam Guardrail), gets an error that retrying will not fix, or you stop it. Without Flashbots, one landed mint does not stop it. |
| Safe (simulate first) | Simulates before sending and skips only wallets the simulation predicts will fail. It does not guarantee success. |

Spam adds the **Retry interval per wallet** field: the shortest gap before one wallet sends again. Empty or 0 is the default pace.

Under the launch method you see when Spam stops and the current **Spam Guardrail** (seconds from when Spam starts, or off). **Change it in Settings** next to it opens the **Settings → Fire Engine → Tasks → Spam Guardrail** field.

When the phase opens later, **Recommended** appears next to Spam. It means Spam fits if you start early and want to send the moment it opens. The launch method does not change until you pick it yourself.

For an UnVault drop, Spam cannot be chosen: the Spam button is greyed out, gets no **Recommended**, and you use **Instant ×1**. Instant ×1 also keeps asking UnVault until the phase opens, and mints as soon as it does. On a signed-order drop like DeBugz your wallet only signs the order UnVault prepares and UnVault sends the mint; on a drop like Genesis your wallet sends the transaction UnVault prepares. For a wallet that UnVault asks for its browser check, the app passes the check with the key saved in **Settings → Integrations → Captcha Solver API Keys**, so you do not need to open the UnVault site. If you stop and reopen the app, it keeps following submitted orders and the mint.

### Mode for OpenSea drops

OpenSea drops have a **Mode** field. It sets how each wallet's signed mint data is fetched.

- With a public phase picked, the field is locked and the task uses the mode the app gives it: **OpenSea API** when your registered OpenSea API keys can fetch that drop, otherwise **Normal Mode**.
- With a phase that is not public (an allowlist and so on), the field starts empty at **Choose a mode**, and the task cannot be made until you pick one.
- The choices are **OpenSea API**, **Dual Mode**, **Normal Mode** and **Anonymous Mode**. The first two can be picked only when your OpenSea API keys can fetch that drop. With no key at all, the field name says **needs OpenSea API key**. What each mode does is under "If you put in a launchpad link" in [Create a task by hand](task-form.md).

Highlight's signed drops show a field to paste each wallet's signed mint data from highlight.xyz. Leave it empty to fetch again when the task starts.

### Two checkboxes

- **Keep scheduled mint data current**: when on, scheduled tasks bring the price, phase and mint data up to date before they start. The preparation finishes before the launch time, so firing is not delayed.
- **Sweep to a safe wallet after mint**: after a successful mint, the NFTs and leftover coin move straight to the safe wallet you enter. Not available with Spam.

For drops on the Stable chain, Spam cannot be picked and **Keep scheduled mint data current** is always on.

## 4. Final review

![Final review](../images/smart-mint-review.png)

It shows the project and chain, phase, number of wallets, quantity per wallet, total quantity, launch method, gas setting and estimated total in one place. If it is right, click **Create mint task**. To read the details again, click **Refresh mint details**.

If something is missing (a phase, wallets, the mode, the gas and so on), no task is made: the screen goes back to the step tab with that field and says why.

Once the tasks are made, an **Open Tasks** button appears. A task made for a phase that opens later has the phase's opening time as its start time; start it from Tasks and it sends at that time. A task made for a phase that is already open has no start time and sends as soon as you start it. → [Running tasks and Boost](running.md)

## When the lookup fails

| Message | What to do |
|---|---|
| R-RPC | It could not reach the chain or the project server. Check your [RPCs](../prepare/rpc-and-chains.md) and try again. |
| R-LINK | It could not read the link. Check the URL or paste the mint contract address. |
| R-RESOLVE | It could not find the mint route. Try again, or use **Use ABI / Hex** to [create a task by hand](task-form.md). |
| No RPC endpoint for this chain | Add an RPC for that chain on the RPC screen. |
| This address is not a contract | You pasted a wallet address. Check the mint contract address. |

If an UnVault link fails because UnVault's server does not answer, the screen looks it up again on its own every 5 seconds, and the result appears by itself once the server answers.

**Recent resolves** at the bottom keeps the projects you looked up. Click one to look it up again; **Clear list** empties it.
