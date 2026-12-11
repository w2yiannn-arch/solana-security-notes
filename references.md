# References

Public documentation and write-ups that pair well with these notes. Every
link below was checked and live at the time of writing.

## Official documentation

- [Solana Developer Documentation](https://solana.com/developers/docs) —
  the official docs for building on Solana: accounts, transactions,
  programs, RPC, and client SDKs. The account model described here is the
  foundation everything in this repository builds on.
- [Solana Cookbook](https://solana.com/developers/cookbook) — short,
  task-focused code examples for common Solana development patterns,
  including PDAs, token operations, and account management.
- [Anchor Documentation](https://www.anchor-lang.com/docs) — the Anchor
  framework's documentation: account types, constraints, CPI, testing, and
  deployment.
- [The Anchor Book](https://book.anchor-lang.com/) — a longer-form guide to
  Anchor, covering program structure, account validation, and the
  framework's security-relevant features in depth.
- [Anchor on GitHub](https://github.com/coral-xyz/anchor) — the Anchor
  framework source code, examples, and release history. Reading how a
  constraint is implemented is often the fastest way to know exactly what
  it does and does not check.

## Security examples and write-ups

- [Sealevel Attacks](https://github.com/coral-xyz/sealevel-attacks) — a
  set of minimal Anchor programs demonstrating common Solana
  vulnerabilities (missing signer checks, owner checks, type cosplay,
  reinitialization, arbitrary CPI, and more) alongside their fixes. The
  clearest hands-on companion to the
  [vulnerability catalog](docs/vulnerability-catalog.md) in this
  repository.
- [Neodyme: "How to Become a Millionaire, 0.000001 BTC at a Time"](https://neodyme.io/blog/lending_disclosure/) —
  a detailed disclosure of a rounding flaw in a token-lending program, and
  an excellent illustration of why rounding direction is a security
  property.
- [Neodyme: "How a Little-Known Solana Feature Made Program Vaults Unsafe"](https://neodyme.io/blog/solana_core_1/) —
  the first part of Neodyme's Solana core series, on PDAs, seeded accounts,
  and how their derivations could collide.
- [Neodyme: "Stake², or How To Cheat The Staking Mechanism"](https://neodyme.io/blog/solana_core_2/) —
  the second part of the series, on account closing, lamport refunds within
  a transaction, and cache consistency in the validator.
- [Neodyme: "Nonce Upon a Time, or a Total Loss of Funds"](https://neodyme.io/blog/nonce-upon-a-time/) —
  the third part of the series, on durable transaction nonces and a
  critical account-writing bug in Solana core.

## How to read these alongside the notes

Start with the Solana documentation for the account model, then the Anchor
documentation and book for how validation is expressed in code. Work
through Sealevel Attacks with the
[checklist](docs/anchor-audit-checklist.md) open, and check each example
against the corresponding catalog entry. Finish with the Neodyme posts for
real disclosures that show how these classes play out in production
systems.
