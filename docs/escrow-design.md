# Escrow Design (Draft v0.1)

## State machine (VCAP-aligned)

```
HELD -> RELEASED   (verification approved)
HELD -> REFUNDED   (verification failed / timeout refund)
HELD -> DISPUTED   (arbitration)
DISPUTED -> RELEASED | REFUNDED
```

## Payout splits

On RELEASE, funds route by the task's split config:

- executor operator wallet (majority)
- robot "self-held" account (income sink for autonomous ops, RODEO-style)
- platform fee (routing + market)
- verification fee (validators / human reviewers)

Splits are fixed at task creation and enforced by the contract.

## Gates

- `proofHash` committed on-chain at submission (SHA-256 of the bundle)
- release only via `verify(proofHash, verdict)` signed by authorized verifier(s)
- timeout escalation: if no verdict within window, dispute path opens
- optional validator quorum (multi-sig) for high-value tasks

## Alignment

- Payment rails: x402 / Circle MPP (USDC) — rail-agnostic interface
- Identity: ERC-8004 executor registration
- Attestation: EAS for verification outcomes

## Open questions

- Who holds keys for the robot "self-held" account in v1 (operator-custodied)?
- Verifier set: single authority vs validator network (Konnex-style ScoreRoot)?
- Fraud liability and insurance pool design.
