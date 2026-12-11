# Solana Security Notes

Practical, original notes on auditing Solana programs — with a focus on
programs written with the Anchor framework. This repository collects the
methodology, checklist, and vulnerability catalog I use as a starting point
when reviewing a Solana program, written so that other builders and
researchers can reuse them.

Solana's programming model is unusual: programs are stateless, all state
lives in accounts, and every account a top-level instruction touches is
supplied by the caller (accounts in a CPI are chosen by the calling
program, and some sysvars can be read via `Sysvar::get()` without being
passed at all). That single fact explains most Solana-specific bugs. A
program that trusts the accounts it is handed — without proving who
signed, who owns each account, and how each address was derived — can
usually be made to act
on attacker-controlled state. These notes are organized around proving those
things, instruction by instruction.

## Contents

| Document | What it covers |
| --- | --- |
| [Audit Methodology](docs/audit-methodology.md) | A step-by-step approach to auditing a Solana program: scoping and threat modeling, mapping instructions and accounts, reviewing validation, CPI and PDA usage, arithmetic and state machines, testing, and reporting findings. |
| [Anchor Audit Checklist](docs/anchor-audit-checklist.md) | A checkbox checklist for Anchor programs, organized by category: signer checks, owner checks, PDA seeds and bumps, initialization, account constraints, CPI, token accounts, arithmetic, sysvars, state machine and business logic, and deployment. |
| [Vulnerability Catalog](docs/vulnerability-catalog.md) | The recurring Solana vulnerability classes — missing signer or owner checks, arbitrary CPI, PDA canonicalization, reinitialization, type cosplay, account confusion, integer issues, account closing and revival, sysvar spoofing, and more — each with impact, detection patterns, and Anchor mitigations. |
| [References](references.md) | Public documentation and write-ups worth reading alongside these notes: official Solana and Anchor documentation, the Solana Cookbook, the Sealevel Attacks examples, and selected Neodyme blog posts. |

## How to use this repository

- **Reviewing a program:** start with the
  [methodology](docs/audit-methodology.md) to scope the work and build a map
  of instructions and accounts, then work through the
  [checklist](docs/anchor-audit-checklist.md) for each instruction. When a
  checklist item looks shaky, look up the corresponding entry in the
  [vulnerability catalog](docs/vulnerability-catalog.md) for the attack shape
  and the standard fix.
- **Building a program:** read the catalog before you write the account
  structs. Most entries reduce to a small number of habits — typed accounts
  instead of raw `AccountInfo`, explicit signer and relationship constraints,
  canonical PDA bumps, and checked arithmetic — that are cheap to adopt at
  design time and expensive to retrofit.
- **Learning Solana security:** read the methodology first for the overall
  picture, then the catalog entry by entry, and follow the
  [references](references.md) for primary sources and worked examples.

These notes are generic and educational. They describe well-known,
publicly documented vulnerability classes and review techniques; they do not
disclose findings about any specific deployed program.

## A note on scope

The material here is written for Anchor programs, because Anchor's account
types and constraints are where most validation decisions become visible in
code. The underlying principles — prove the signer, prove the owner, prove
the address, prove the relationship between accounts — apply equally to
native (non-Anchor) Solana programs; only the enforcement mechanism changes.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Andriansyah.
