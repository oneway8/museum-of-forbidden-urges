# SOLD! — Auction House Meltdown 3D on GIWA

A crazy first-person **3D** auction game from the **Museum of Forbidden Urges**, built with Three.js in a single `index.html` (Three.js loads from the jsDelivr CDN; everything else is original code and primitive-built 3D art — no copied assets, text, or code).

Play: https://oneway8.github.io/museum-of-forbidden-urges/

## How to play

You are the auctioneer, seated behind a huge desk with a gavel in hand. Absurd lots roll onto the pedestal — invisible socks, a haunted toaster, the CEO's chair, one (1) cloud, a single left shoe.

- **RAISE! / Space** — pump the price. Paddles fly, bidders shout.
- **+$1M** — skip the small talk.
- **SOLD! / Enter** — slam the gavel. Giant typography. The crowd cheers or protests.
- Overprice too hard (or sell 5 lots) and the room **riots**. You stand up.
- **Move:** virtual joystick / WASD / arrows. **Look:** drag. **SWING:** big red button / Space / tap a bidder — rush in and knock them flying.
- **DASH:** button / Shift / double-tap joystick — burst through the crowd.
- Angry bidders chase and **grab** you — mash SWING to break free.
- 10 knockdowns unlocks **THROW** (spinning gavel). At 16, the richest bidder gets in your face. Then topple the golden founder statue.

## GIWA

Optional: connect a wallet, switch to **GIWA Sepolia (chain ID 91342)**, and record your result as a 0 ETH self-transaction with your score in the data field. Testnet only — not real money. Faucet: https://faucet.giwa.io

## Run locally

Serve the folder over HTTP (ES modules + import maps need http, not `file://`):

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Requires WebGL and internet access for the Three.js CDN.
