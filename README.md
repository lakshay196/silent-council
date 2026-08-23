# Silent Council

Verified, anonymous student voting for NITK — on Ethereum.

**Live app:** [https://silent-council-six.vercel.app](https://silent-council-six.vercel.app)

Built for [Road to Devcon — NITK Surathkal](https://road-to-devcon-nitk-surathkal.devfolio.co/overview)  
Track: **Make Private Apps using Ethereum**

---

## What it is

Campus votes today run on Google Forms and WhatsApp. Those leak who voted, and the count can be changed.

Silent Council does three things at once:

1. **Verify** that the voter has an allowed college email (`@nitk.edu.in`). For this hackathon demo we also allow `@gmail.com` so judges can try it.
2. **Hide** the email onchain. The chain stores a **nullifier** (a hash), not the email.
3. **Publish** the tally on **Base Sepolia**. Anyone can check the transaction. Nobody can vote twice on the same proposal.

Demo loop: connect wallet → verify → open a proposal → vote → try again → rejected.

---

## How a vote works

```
Student                  Our backend                 Base Sepolia
   |                          |                            |
   |  Connect wallet          |                            |
   |  Prove email (ZK / OTP)  |                            |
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

**What we use (not reinvent):** zk.email for email proofs, EAS on Base Sepolia, wallets via RainbowKit.

Hackathon note: the live demo uses a fast verify path plus **email OTP as fallback** if the ZK prover is slow. Production would use only the ZK path. OTP is **not** zero-knowledge — the server sees the email. Domain checks (`nitk.edu.in` / `gmail.com`) apply to both paths.

---

## Try it

1. Open the [live app](https://silent-council-six.vercel.app).
2. Use MetaMask (or another wallet) on **Base Sepolia**.
3. Click **Verify**, then open a proposal and vote.
4. Vote again on the same proposal — it should fail.
5. Optional: open the tx on [Basescan](https://sepolia.basescan.org).

You need a little Base Sepolia ETH in the wallet you connect.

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
- **Identity:** `@zk-email/sdk`, email OTP fallback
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
