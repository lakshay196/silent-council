# Silent Council

Campus voting demo for NITK — on Ethereum.

**Live app:** [https://silent-council-six.vercel.app](https://silent-council-six.vercel.app)

Built for [Road to Devcon — NITK Surathkal](https://road-to-devcon-nitk-surathkal.devfolio.co/overview)  
Track: **Make Private Apps using Ethereum**

---

## What it is

Campus votes today often run on Google Forms and WhatsApp. Silent Council explores verifiable onchain tallies and limits repeat votes by a registered nullifier.

Silent Council does three things at once:

1. **Verify** a demo wallet with a mock email derived from its address, or use email OTP with an allowed `@nitk.edu.in` or `@gmail.com` address.
2. **Keep the email offchain.** The contract stores a **nullifier** (a hash), not the email.
3. **Publish** the tally on **Base Sepolia**. Anyone can check the transaction. A registered nullifier can vote once per proposal.

Demo loop: connect wallet → verify → open a proposal → vote → try again → rejected.

---

## How a vote works

```
Student                  Our backend                 Base Sepolia
   |                          |                            |
   |  Connect wallet          |                            |
   |  Demo verify / email OTP |                            |
   | ------------------------>|  Check domain              |
   |                          |  Hash email → nullifier    |
   |                          |  Sign + register voter  -->|  verifyVoter()
   |  Cast Yes / No / Abstain |                            |
   | ------------------------>|  Sign ballot               |
   |                          |  Submit vote            -->|  vote()
   |                          |                            |
   |  Tally updates           |                            |
   |  Second vote blocked     |                            |
```

**What we built:** the voting contract, issuer signatures, APIs, and the app.

**Integrations:** RainbowKit for wallets, Supabase for email OTP and proposal data. The repository also contains zk.email SDK integration and an EAS schema reference; the current UI does not submit a ZK proof or mint an EAS attestation.

Hackathon note: the primary button uses a **mock identity** tied to the connected wallet. Email OTP is available as an alternative and is **not** zero-knowledge — the server sees the email. Domain checks (`nitk.edu.in` / `gmail.com`) apply to OTP; the mock path uses a generated `@nitk.edu.in` address.

**Privacy limit:** `nullifierToWallet` is public on the contract, and vote events include the nullifier. An observer can link a vote to its registered wallet. This demo does not provide anonymous ballots. The mock path also does not establish one person per wallet.

---

## Try it

1. Open the [live app](https://silent-council-six.vercel.app).
2. Use MetaMask (or another wallet) on **Base Sepolia**.
3. Click **Verify demo wallet** (or use email OTP), then open a proposal and vote.
4. Vote again on the same proposal — it should fail.
5. Optional: open the tx on [Basescan](https://sepolia.basescan.org).

You need a little Base Sepolia ETH in the wallet you connect.

---
##Troubleshooting
## Troubleshooting

If you face issues while running or testing Silent Council, check the following:

- **Wallet connection issues:** Make sure your wallet is unlocked and connected to the application.
- **Incorrect network:** Switch your wallet to the Base Sepolia testnet before interacting with the voting contract.
- **Transaction failures:** Check whether your wallet has sufficient Base Sepolia ETH to pay for gas fees.
- **Email verification issues:** Use an allowed email address (`@nitk.edu.in` or `@gmail.com`) when testing the email OTP flow.
- **Local setup issues:** Verify that the required environment variables are configured in `frontend/.env.local`.

For local development, never share or commit private keys, API secrets, or `.env.local` files.
---

## Onchain

| | |
|---|---|
| Network | Base Sepolia (`84532`) |
| Voting contract | [`0x4838024E8611d4E67fe6B9f6f43559A7e0971130`](https://sepolia.basescan.org/address/0x4838024E8611d4E67fe6B9f6f43559A7e0971130) |
| EAS | [`0x4200000000000000000000000000000000000021`](https://sepolia.basescan.org/address/0x4200000000000000000000000000000000000021) |
| Contract source | [`contracts/SilentCouncil.sol`](contracts/SilentCouncil.sol) |
| Deploy notes | [`contracts/DEPLOYMENT.md`](contracts/DEPLOYMENT.md) |

Nullifier (simplified): `keccak256(normalizedEmail + salt)`

The contract binds one nullifier to one wallet and one vote per proposal.

---

## Stack

- **App:** Next.js 15, TypeScript, Tailwind, shadcn/ui
- **Wallet:** RainbowKit, wagmi, viem
- **Chain:** Solidity 0.8.20, OpenZeppelin ECDSA, Base Sepolia
- **Identity:** mock demo verification, email OTP; `@zk-email/sdk` integration is present but unused by the current UI
- **Data:** Supabase (proposals + vote metadata, no email onchain)
- **Host:** Vercel

---

## Run locally

```bash
git clone https://github.com/lakshay196/silent-council.git
cd silent-council/frontend
cp .env.example .env.local
# fill secrets — never commit .env.local
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Required env names are in [`frontend/.env.example`](frontend/.env.example).  
`ISSUER_PRIVATE_KEY` is a **64-character hex private key**, not a wallet address. It never uses a `NEXT_PUBLIC_` prefix.

---

## Repo layout

```
frontend/     Next.js app + API routes
contracts/    SilentCouncil.sol + deployment notes
```

---

## Team

- **Lakshay** — app, UX, demo
- **Krishna** — contract, backend, onchain integration
