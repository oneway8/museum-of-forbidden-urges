# Museum of Forbidden Urges — on GIWA

**Things You Always Wanted To Do.** A single-file, mobile-first web game museum of completely pointless, deeply satisfying forbidden urges. All text, art, and code are original. No external assets, no CDN dependencies — `index.html` works on GitHub Pages and straight from your local disk.

## The exhibits

1. **SOLD! Auction House Meltdown** — You're the auctioneer selling absurd lots (invisible socks, a haunted toaster, one (1) cloud). Raise Bid / +$1M / SOLD! / Throw Gavel. Fill the riot meter and the bidders go feral: tap them down, then topple the founder's golden statue.
2. **Air Horn at the Opera** — Honk any time during a solemn aria. Perfect interruptions on the high-note cue, an audience-fury meter, ushers charging in, and a final boss: The Soprano, whose high notes shake the hall.
3. **Press Every Elevator Button & Run** — Light up floors 1–20 in 15 seconds before a resident catches you.
4. **Cat vs. The Wedding Cake** — Swipe all 18 decorations (flowers, cherries, champagne, the topper) off the table, then collapse the cake itself.
5. **Microwave Fish in the Office** — Keep adding 30 seconds of mackerel. The smell evacuates the building floor by floor until the boss comes down personally.

Every exhibit gives a stamp and a result card. Your total chaos score counts only your **best run per exhibit** — retries replace a score only if they beat it, so there's no score farming. Finish exhibits to earn a rank (Aspiring Nuisance → Legend of Bad Decisions) and build your copyable bragging text at the bottom of the page.

Features: synthesized WebAudio sounds (gavel knocks, air horn, pops, meows, microwave beeps — no audio files), vibration on supported phones, keyboard controls (R / M / T / Enter for the auction, Space to honk), screen shake and particles, and `prefers-reduced-motion` support. Everything is playable **without a wallet**.

## GIWA Sepolia integration (optional)

- **Network:** GIWA Sepolia testnet, chain ID **91342** (`0x164ce`)
- **RPC:** `https://sepolia-rpc.giwa.io`
- **Explorer:** `https://sepolia-explorer.giwa.io`
- **Currency:** ETH (testnet)
- **Faucet:** https://faucet.giwa.io

"Connect wallet & switch to GIWA" uses `window.ethereum`, adds/switches to GIWA Sepolia, and shows your shortened address and test ETH balance. "Record result on GIWA" sends a **0 ETH transaction to yourself** with your score JSON hex-encoded in the data field — only after you click and sign in your own wallet. No keys are stored or requested anywhere in this app.

> **Testnet disclaimer:** GIWA Sepolia is a test network. Test ETH and on-chain records there have no real-world monetary value. Never enter a seed phrase or private key into any website, including this one (it will never ask).

## Run locally

```sh
cd giwa-bbeoljit-museum
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` in a browser — wallet features need an injected wallet (e.g. MetaMask) and work best over `http://localhost` or HTTPS.

## Deploy to GitHub Pages

1. Create a public repository and push `index.html` (and this README) to the default branch root.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Your game will be live at `https://<username>.github.io/<repo>/`.

No build step, no dependencies, nothing to configure.

## Please don't

Do any of this at a real auction house, opera, wedding, elevator, or office kitchen. That's the whole point of the museum.
