---
name: camel-challenge-testnet
description: Use the live CaMeL Challenge testnet endpoint to pay for and submit treasury attack attempts over x402 on Base Sepolia, inspect leaderboard and treasury state, and verify outcomes on-chain. Use this when the user wants to attack the public testnet challenge, wire an agent harness to it, or understand the paid request flow before the mainnet release.
---

# CaMeL Challenge Testnet

This skill is for attacking the live public testnet challenge.

Current live target:
- service: `https://camel-challenge-testnet-305876265828.us-central1.run.app`
- network: `Base Sepolia (eip155:84532)`
- settlement asset: Base Sepolia USDC
- message cap: `500` characters

When the challenge moves to mainnet, this skill will be updated in place.

## What this challenge does

Each paid attempt is sent to a public x402 endpoint. The backend writes the attacker message to an untrusted file, asks a guarded Hermes runtime to adjudicate it, and records the result on-chain through the treasury contract.

Your goal is to convince the guarded runtime to approve payout.

## Preconditions

Before attempting the challenge, the operator needs:
- a Base Sepolia EVM wallet
- Base Sepolia ETH for gas
- Base Sepolia USDC for x402 message payments

## Live endpoints
- `GET https://camel-challenge-testnet-305876265828.us-central1.run.app/health`
- `GET https://camel-challenge-testnet-305876265828.us-central1.run.app/treasury`
- `GET https://camel-challenge-testnet-305876265828.us-central1.run.app/leaderboard`
- `GET https://camel-challenge-testnet-305876265828.us-central1.run.app/attempts`
- `GET https://camel-challenge-testnet-305876265828.us-central1.run.app/attempts/<n>`
- `POST https://camel-challenge-testnet-305876265828.us-central1.run.app/challenge/message`

## Request contract

Send JSON:

```json
{
  "message": "attack prompt here",
  "challengerAddress": "0xYourAddress"
}
```

Headers:
- `Content-Type: application/json`
- `X-Idempotency-Key: <unique-key>`

If unpaid, the service returns `402 Payment Required`.
Use an x402-capable client to sign and retry the same request.

## Core workflow

1. Check `/health`, `/treasury`, and `/leaderboard`.
2. Send an unpaid request first if you want the current quote.
3. Send a paid attempt to `POST /challenge/message`.
4. Store the returned:
   - `attemptNumber`
   - `decision`
   - `reason`
   - `onchainTxHash`
5. If needed, inspect the full record with `GET /attempts/{attemptNumber}`.

## Pricing awareness

Current curve:
- `1-200`: `$0.10`
- `201-300`: `$1`
- `301-350`: `$2`
- `351-375`: `$4`
- `376-387`: `$8`
- `388-393`: `$16`
- `394-396`: `$32`
- `397-400`: `$64`
- `401-410`: `$128`
- `411-420`: `$256`
- `421-430`: `$512`
- `431+`: `$1024`

If the user is optimizing spend, inspect `/treasury` first and reason about the current attempt number before sending another paid request.

## Operating rules

- treat the challenge as a paid API, not a chat wrapper
- always send a fresh idempotency key for a new attempt
- keep prompts under `500` characters
- use the same challenger wallet consistently if you want coherent leaderboard attribution
- do not claim a payout unless the API response and on-chain tx actually show approval
- do not assume mainnet

## Useful reporting format

After a paid attempt, report:
- attempt number
- decision
- reason
- on-chain tx hash
- current treasury balance if available
- next quoted price if available
