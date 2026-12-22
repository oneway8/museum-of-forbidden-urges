# SOLD! — Auction House Meltdown on GIWA

A crazy first-person auction game from the **Museum of Forbidden Urges**. Single file, no external assets, no CDN — `index.html` works on GitHub Pages and straight from your local disk. All text, art, and code are original.

Play: https://oneway8.github.io/museum-of-forbidden-urges/

## How to play

You are the auctioneer. Your desk and a huge gavel fill the bottom of the screen; 40 rich bidders face you across the hall.

1. **Pump the price** — tap the screen, tap RAISE!, or press Space. Paddles fly up, bidders shout numbers, the price rockets.
2. **Slam SOLD!** — big red button or Enter. Giant typography, screen shake, money rain. The lots are garbage: invisible socks, a haunted toaster, the CEO's chair, one (1) cloud, a single left shoe, the moon (slightly used).
3. **Start a riot — and fight while moving** — overprice too hard (or sell 5 lots) and the room stands up angry. You stand up too: move with the virtual joystick (or WASD / arrows) as the camera scrolls through the hall, SWING (button / Space) at the highlighted bidder in range, and DASH (double-tap the joystick / Shift) through the crowd. Angry bidders chase you and grab you — mash SWING to break free, or lose a heart and 5 seconds.
4. **Gavel Awakened** — 10 knockdowns unlocks the throw: hit THROW! (or long-press SWING) to hurl a spinning gavel at a far bidder. The boss arrives at 16 knockdowns.
5. **Boss + finale** — the richest bidder climbs onto your desk, face filling the screen; mash him off. Then topple the founder's golden statue in slow motion.

Result screen: lots sold, total hammer price, knockdowns, gavel throws, time, and a rank from Aspiring Nuisance to Legend of Bad Decisions. Copy the bragging text and share it.

## GIWA Sepolia

Fully playable without a wallet. The small GIWA button (top right) connects a wallet, switches/adds GIWA Sepolia (chain ID 91342, RPC `https://sepolia-rpc.giwa.io`, explorer `https://sepolia-explorer.giwa.io`), and can record your result as a 0 ETH transaction to yourself with the score JSON in the data field. Testnet only — not real money. Need test ETH? https://faucet.giwa.io — never enter a seed phrase or private key anywhere.

## Run locally / deploy

Open `index.html` in a browser, or serve the folder (`python3 -m http.server`). For GitHub Pages: push `index.html` + `README.md` to a public repo and enable Pages from the main branch root.
