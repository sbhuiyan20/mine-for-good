# Mine for Good — Full Plan

## Mission
Build a social nonprofit that stands with the crypto movement by teaching people how blockchain mining really works, and by turning idle, *voluntarily lent* compute into small, transparent donations for charity — without stealing compute, without ruining electricity bills, and without promising profit that doesn't exist.

Owner: Shaminuzzaman Bhuiyan — GitHub: sbhuiyan20
Status: Demo built, plan v1 — Dec 6, 2026
Charity DOGE wallet: Hidden — owner only, not published in this public plan. All profit adds up into this wallet.
Treasury rule: All profit adds up into the owner's private charity DOGE wallet. All mining payouts, browser mining earnings, and donations accumulate first in that wallet. Any splits — lender share, charity use, costs — are paid out transparently from this wallet, with totals shown without publishing the full address.
Commission rule: Private — owner only. The owner's commission stays in the wallet he gave. It is kept in that wallet, it adds up there, and it is not paid out to anyone else. Do not reveal the commission rate or amount to lenders.

## Vision
A world where anyone — even with no money, no rig, and no technical background — can learn how crypto really works, participate safely, and turn spare, idle compute into real help for their community.

Crypto should not be only for people who can buy a $5,000 ASIC or pay for expensive electricity. It should be a tool for learning, inclusion, and giving. Mine for Good exists to make that true, honestly and transparently.

We will be known not for how much we mine, but for how clearly we teach, how openly we report, and how fairly we share.

## Social Impact
This is a social impact project first, a mining project second.

**1. Financial and digital literacy**
Teach low-income families, students, and newcomers in plain language — in Bangla and English — what Bitcoin, Ethereum, Dogecoin, and Litecoin actually are, what they are not, and how scams work. No hype, no guaranteed returns, no paid verification.

Goal: free workshops and short videos that help 100 people in the first year set up a wallet safely, read a profitability calculator, and spot a cloud-mining scam.

**2. Inclusion without expensive hardware**
Use what people already have — a laptop, a borrowed GPU, a browser — to participate. No one needs to buy a rig to learn. The opt-in browser demo lets anyone contribute 5 minutes of CPU and see exactly where it goes.

Goal: 500 demo participants in year one, all opt-in, all with visible charity wallet totals.

**3. Transparent charity**
Every coin mined for charity goes to a public wallet anyone can check on the blockchain explorer. Every payout is listed. No hidden fees, no private charity wallet.

Goal: publish a quarterly transparency report — mined, received, donated, spent — even if the amounts are small. Small and honest beats big and hidden.

**4. Reuse, not waste**
Use idle compute that would otherwise sit unused, instead of buying new hardware. Encourage lenders to use existing gaming PCs and old GPUs, set power limits, and pause when electricity is expensive. This also teaches energy awareness — in NYC, the agent will often say "pause, you are losing money."

Goal: 0 new ASICs bought for the nonprofit in year one. All mining uses existing or borrowed hardware.

**5. Community and trust**
Build a community where people help each other, share what they learned, and hold the project accountable. The nonprofit does not take custody of lenders' funds, does not sell mining contracts, and does not promise income.

Impact is measured in people taught, scams avoided, wallets verified, and dollars donated transparently — not in hashrate.

## Tax — donating crypto
This is general education, not tax advice. Talk to a CPA before you file.

**For donors in the US:**
- Donating crypto directly to a qualified US nonprofit — a 501(c)(3) — can be more tax-efficient than selling it first and donating cash.
- If you held the crypto for more than 1 year and donate it directly: you generally do not pay capital gains tax on the appreciation, and you may deduct the fair market value on the day of donation if you itemize.
- If you held it for 1 year or less: your deduction is generally limited to your cost basis (what you paid), not the current value.
- If you sell first, then donate cash: you pay capital gains on the sale, then donate what's left. Direct donation avoids that sale step.
- You need a receipt from the nonprofit with the date, amount, and coin. For donations over $500, the IRS generally requires Form 8283. For donations over $5,000, you generally need a qualified appraisal, except for some publicly traded crypto — check current IRS rules with your CPA.
- You must itemize to claim it. If you take the standard deduction, you generally cannot claim it separately.

**Important for Mine for Good:**
- Donations are only tax-deductible in the US if Mine for Good is a registered 501(c)(3). Right now it is not yet registered, so do not promise donors a tax deduction yet.
- Steps to make donations deductible: register the nonprofit, get an EIN, file Form 1023 with the IRS, get 501(c)(3) status, then use a crypto donation platform like The Giving Block or Engiven, or accept directly to the treasury wallet and issue receipts.
- For the nonprofit receiving crypto: record the fair market value on receipt, report it, and decide when to convert to USD for charity use. Keep records of every donation and payout.
- For lenders: mining income is generally taxable as ordinary income at fair market value when received, in the US. Lenders should keep records and talk to a CPA. Donating their payout to charity may also be deductible if they donate to a 501(c)(3).

**For donors outside the US:** rules are different by country. Do not assume US rules apply.

**Do not promise:** No guaranteed tax saving, no specific dollar amount, no "tax-free" claim. Always say "check with your CPA."
- There is no cheap, profitable mining rig you can run at home in New York City on Con Edison (37–42¢/kWh). Most miners only break even at 3–7¢/kWh.
- BTC is SHA-256, ASIC-only. ETH cannot be mined at all since The Merge, Sep 15, 2022 — it is proof-of-stake now.
- DOGE + LTC are Scrypt, merged-mined together, ASIC-only. GPU cannot compete.
- GPU mining in 2026 is for other coins: Kaspa, Ravencoin, Ergo, Ethereum Classic, Pearl, Quantus, etc. — $0.50–$2.00/day per GPU at best, often negative in NYC.
- CPU mining is for Monero (RandomX) and similar coins — pennies per day.
- Browser mining is ~200 H/s on a laptop, ~$0.01/day, vs ~6,300 H/s with XMRig on the same laptop.
- AI agents cannot create hashrate. They can scout, calculate, and coordinate — they cannot mine by themselves.

This project is educational and charitable first. Mining income is a demo, donations are the real funding.

## What we are building

### 1. Opt-in browser mining demo (Done — Phase 0)
A demo page with a placeholder DOGE wallet for safe testing.
- No auto-start. Explicit consent button only.
- CPU selector: 10% / 20% / 50%, default 20%.
- Live dashboard: status, hashrate, time, shares, estimated DOGE.
- Auto-pause: tab hidden, offline, low battery, mobile.
- Transparency card: charity wallet address with copy button, total mined, explorer link.
- Honest earnings math on the page.
- Uses Earnify (open-source, MIT) MinotaurX via zpool, `c=DOGE`, 10% platform fee, 90% to publisher wallet.
- Falls back to clearly-labelled simulation when Earnify cannot load.

To go live: replace the placeholder DOGE address with a fresh nonprofit DOGE wallet.

### 2. AI Scout Agent — Option A (Phase 1)
Agents that continually watch for *legit* opportunities. No auto-trading without human approval.

**Scout:** Checks WhatToMine, hashrate.no, Suprnova, CoinGecko new listings, MinerList every 30 min.
- Flags only if net profit > $0.50/day at the lender's real electricity rate AND the coin has real pool + exchange volume.

**Calculator:** Takes hardware + electricity rate and outputs: mine this / pause this / switch to this.
- Example Dec 6, 2026 at $0.10/kWh, RTX 4070: Pearl $1.25/day, Quantus $1.16/day. At NYC $0.42/kWh, Pearl drops to ~$0.16/day.
- Best CPU coin Dec 6: Xelis ~$0.16/day on Ryzen 9 7950X. Monero below break-even at $0.10/kWh.

**Reporter:** Posts to a public dashboard. No private keys in the agent, read-only wallets, no auto-send.

Safety rules: read-only, no keys, lender can pause anytime, human approves every switch.

### 3. Ethical GPU lending pool (Phase 2)
Borrow, don't steal. This is the NiceHash / Vast.ai model, not cryptojacking.

Cryptojacking = unauthorized use, victim pays electricity, hidden.
Ethical lending = opt-in install, lender sees hashrate / power / temp / earnings / electricity cost, lender sets max power %, hours, pause button, transparent split on-chain.

Lender payout rule: Private — owner only. Do NOT share the exact payout rate, commission, or wallet details with lenders. Lenders are paid in DOGE per a private agreement, tracked by their shares / hashrate, with a payout record for what they receive. The exact rate is not published in this public plan.
- Lender pays electricity, so the dashboard must show electricity cost estimate.
- In NYC, most lenders will lose money mining — the agent must tell them to pause. Lenders with cheap power outside NYC can make a little.
- Renting GPU for AI work pays more than mining: e.g. RTX 5090 $0.30–$0.60/GPU-hour on Vast.ai. The pool should offer AI rental as an option later.

### How lenders get paid
1. Lender signs up with their own DOGE wallet address (or BTC wallet if they prefer BTC). This is their payout wallet — we never ask for their private key, only the public address.
2. Their GPU mines. The pool tracks their shares / hashrate, so we know exactly how much they earned.
3. All profit first adds up into the owner's private charity DOGE wallet (the central treasury, hidden from public). Nothing is paid directly from the pool to the lender.
4. Payout rule: Private — owner only. Do not share the exact rate with lenders. The lender is paid in DOGE from the owner's wallet, per a private agreement, tracked per lender by shares / hashrate. The lender gets a payout record with amount, date, and transaction hash, so they can verify what they received, without seeing the owner's totals or commission.
5. Lender can choose: get paid in DOGE (default, from the treasury), or get paid in BTC — we convert their payout to BTC first, then send it. ETH and LTC are the same: convert, then send. No direct ETH mining.
6. Lender can pause anytime, change their payout wallet, or donate their payout to charity instead. If they stop, they still get paid for what they already earned, once the private threshold is reached.
7. If mining loses money after electricity, the dashboard must show them the net loss, so they can choose to pause.

How lenders still get paid in BTC / ETH / DOGE / LTC:
- Mine the most profitable GPU coin, auto-convert via pool to BTC (NiceHash model).
- ETH: mine GPU coins and convert, or rent for AI and buy ETH. No direct ETH mining.
- DOGE/LTC: need a Scrypt ASIC lender for merged mining, or convert GPU earnings to DOGE/LTC.

### 4. Transparency & charity (Phase 3)
- Charity wallet is hidden — owner only. Totals are public, full address is not.
- Public dashboard: total mined, total donated, visitor count, pool payouts with totals and payout dates, without publishing the full wallet address.
- Quarterly report: what was mined, what was donated, what was spent, and lender payouts paid.
- Workshops: wallet setup, how to spot mining scams, why ETH can't be mined, how to read a profitability calculator.

## Coins — BTC / ETH / DOGE / LTC

| Coin | Algorithm | Mine directly with borrowed GPU? | Real way with borrowed GPU |
|---|---|---|---|
| BTC | SHA-256 | No — ASIC only | Mine GPU coins, convert to BTC |
| ETH | PoS since 2022 | No — mining ended | Mine GPU coins, convert to ETH, or rent GPU for AI and buy ETH |
| DOGE | Scrypt, merged with LTC | No — Scrypt ASIC only | Need ASIC lender, or convert GPU earnings to DOGE |
| LTC | Scrypt, merged with DOGE | No — Scrypt ASIC only | Same as DOGE, they come together |

## Repo structure
```
README.md
PLAN.md — this file
LICENSE — MIT
demo/
  index.html — opt-in browser mining demo (Earnify + simulation fallback)
agents/
  scout.md
  calculator.md
  reporter.md
docs/
  ethics.md — consent, transparency, no-cryptojacking rules
  coins.md — BTC/ETH/DOGE/LTC reality table
  earnings.md — honest math, Dec 2026 snapshots
```

## Roadmap
- Phase 0 — Done: Demo page built, placeholder wallet, simulation fallback verified.
- Phase 1 — Next: Build Scout + Calculator as a read-only script, test with Bitaxe + laptop CPU + one borrowed RTX 4070.
- Phase 2: Ethical lending pool MVP, 3–5 volunteer lenders, private payout agreement, public dashboard.
- Phase 3: Charity payouts, workshops, transparency report.
- Phase 4: AI rental option, community growth.

## Ethics — non-negotiable
1. Consent before, not a cut after. Giving a cut after taking compute without asking is still stealing.
2. No hidden mining, no background run after uninstall, no website script that starts on visit.
3. Show electricity cost, wear, heat. If it loses money, say so.
4. No guaranteed returns. No "free BTC" claims.
5. No private keys in agents. No auto-trading without approval.
6. All charity wallets public and verifiable.

## Risks
- Profitability flips daily with price and difficulty. New coins lose value fast.
- NYC electricity makes most home mining unprofitable.
- Browser mining earns pennies and can be blocked by antivirus if not opt-in.
- Flash-loan arbitrage needs Solidity, gas money, speed — not a $0 beginner project.
- Scams: cloud mining contracts promising guaranteed returns, phone mining apps, "ETH mining" offers.

## License
MIT — free to use, copy, and improve for nonprofit / educational use, with attribution.
