# Quiet Payroll

**See what your payroll reveals on BNB Chain — then see the same payroll shielded.**

Quiet Payroll is a single-page, zero-dependency educational demo built for the
BNB Privacy Hackathon, AnomaPay track ("Onchain Privacy Made Easy"). Enter a
demo payroll and compare, side by side, what plain BNB Chain transfers reveal
to anyone with a block explorer versus what stays hidden when the same payroll
is settled through AnomaPay shielded transfers.

- **Live demo:** https://asuralyw1.github.io/quiet-payroll-anomapay/
  *(goes live once GitHub Pages is enabled on this repository)*
- **Track:** AnomaPay — Onchain Privacy Made Easy
- **Entry type:** LLM-assisted privacy-education web app, explicitly welcomed
  by the track brief

## The problem

Paying a team in stablecoins on BNB Chain is fast and cheap — and public by
default. From plain transfers alone, anyone can read, forever:

- every employee's exact salary and wallet,
- the company's total monthly burn,
- the full pay ranking (negotiation leverage for competitors and recruiters),
- payday timing, linkable to each wallet's other activity.

Most founders never see their own payroll from the explorer's point of view.
Quiet Payroll shows that leak with the visitor's own numbers first, because
the leak is the lesson.

## What the demo does

1. **Your payroll** — editable demo rows (name + monthly pay in USDT). Data
   never leaves the browser; there is no backend, wallet, or tracking.
2. **Plain BNB Chain transfers** — the explorer's view: each salary, total
   payroll, highest-paid employee and ranking, payday/wallet linkage.
3. **Shielded via AnomaPay** — recipient and amount hidden per payment, total
   and ranking hidden, with the honest limit stated up front: shielding and
   unshielding edges remain visible at the forwarder, per AnomaPay's published
   guarantees.
4. **Selective-disclosure receipt** — a SHA-256 hash commitment
   (`name | amount | USDT | salt`) an employee can open to a landlord or tax
   office to prove their own payment, without exposing any colleague's pay.
   The hash alone reveals nothing about anyone else.

## Honest scope

This is an educational, non-custodial demo. It does **not** move funds and does
**not** integrate the AnomaPay SDK yet — backend/indexer access requires
Heliax-issued credentials, which this entry does not have. It invents no
transaction hashes and makes no earnings claims. The shielded column describes
AnomaPay's published privacy guarantees, including their documented limits.
Not financial advice, not an audit of AnomaPay.

Roadmap once Heliax credentials are available: wire the shielded column to the
real AnomaPay SDK (shield → shielded payroll transfers → employee unshield),
replace the demo receipt with a receipt over the actual shielded payment, and
add a CSV import for a real (local-only) payroll file.

## Run it

Open `index.html` in any modern browser — no build step, no dependencies, no
network calls. Or serve this folder with any static host (GitHub Pages is what
the live demo uses).

## Tech

One self-contained `index.html`: vanilla HTML/CSS/JS, Web Crypto
(`crypto.subtle.digest`) for the receipt commitment, `crypto.getRandomValues`
for the receipt salt. AI disclosure: built with LLM assistance, as the track
brief welcomes; all privacy claims were checked against AnomaPay's published
guarantees and the limits are stated in the page itself.
