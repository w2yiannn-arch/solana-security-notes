# Solana Program Audit Methodology

A step-by-step approach to auditing a Solana program. The order matters:
understand what the program is supposed to do and what it holds before
reading handler code line by line, and build an explicit map of instructions
and accounts before judging any single check. Most Solana bugs are not
subtle logic errors — they are missing proofs about accounts the caller
supplied. A map makes those missing proofs visible.

## 1. Scoping and threat modeling

Start by pinning down exactly what is being reviewed.

- **Fix the scope.** Record the repository, the commit or release, the
  program IDs in scope, and which programs are explicitly out of scope
  (clients, frontends, off-chain services, third-party programs the code
  calls). If the deployed binary matters, note how it will be matched to the
  source.
- **Identify the assets.** List what the program custodies or controls:
  lamports in vaults, SPL tokens, mint or freeze authorities, upgrade
  authority, admin keys, oracle-fed prices, and any state whose corruption
  would move value (balances, shares, debt, votes).
- **Name the actors.** Users, admins, keepers, liquidators, other programs
  calling via CPI, and a fully adversarial caller who can build arbitrary
  transactions with arbitrary accounts. On Solana the adversarial caller is
  the default assumption, not an edge case: anyone can submit any
  instruction with any account list.
- **Write down the invariants.** For each asset, state what must always be
  true: total shares are backed by the vault's assets at the stated
  exchange rate (in a yield-bearing vault, shares outstanding will not
  equal total deposits once yield, losses, or fees accrue), a vault can
  only pay its owner, an escrow can only settle once, a config can only
  change under the admin key. Invariants written down early become test
  cases and fuzzing properties later.
- **Note the trust assumptions.** Which external programs, oracles, and keys
  does the design trust, and what happens if each one misbehaves or is
  compromised? A finding that depends on a trusted key being malicious is
  usually informational; a finding that needs no trust at all is not.

## 2. Mapping instructions and accounts

Before reviewing logic, build two tables.

**Instruction map.** For every instruction handler, record:

- its purpose and the state transition it performs;
- who is allowed to call it, and how that is proven;
- which accounts it reads, which it writes, and which it creates or closes;
- which other programs it invokes via CPI, and with what signer seeds;
- the arguments it accepts and the ranges that make sense for them.

**Account map.** For every account type, record:

- who owns it (which program), and how that ownership is checked;
- how its address is derived — PDA seeds, or a keypair — and who can create
  it;
- its layout, discriminator, and size, including how variable-length data
  is bounded;
- which fields are authorities or links to other accounts, and which
  instructions rely on those links;
- its lifecycle: creation, initialization, mutation, closing, and whether
  the address can ever be reused.

In Anchor code, the `#[derive(Accounts)]` structs are the natural source for
both tables. Read them before the handlers: they declare what validation
Anchor performs automatically, and — just as importantly — what it does not.

## 3. Reviewing account validation

This is the highest-yield phase of a Solana audit. For each instruction,
take every account in turn and ask four questions:

1. **Identity** — is this the specific account the instruction means to act
   on, or could the caller substitute a different account of the same type?
   PDA seed constraints, stored keys compared with `has_one`, and address
   constraints answer this; a bare typed account does not.
2. **Ownership and type** — is the account owned by the expected program,
   and does it hold the expected data type? Anchor's `Account<'info, T>`
   checks the owner and the discriminator — 8 bytes by default, but
   overridable since Anchor 0.31 (including to 1 byte), and derived from
   the struct name, so same-named structs and instantiations of a
   generic struct share the default. Token and mint accounts
   (`Account<'info, TokenAccount>`, `Account<'info, Mint>`) have no
   Anchor discriminator to check; owner and SPL layout validation carry
   that weight. `UncheckedAccount` and raw `AccountInfo` check neither
   owner nor type, so every use needs a manual proof.
3. **Authorization** — did the right key sign? A stored authority field
   compared against a passed-in key proves nothing without a `Signer`
   check; the caller can pass the real authority's public key without
   holding its private key.
4. **Relationships** — do the accounts belong together? A vault, its mint,
   its token account, and its owner must be bound to each other, not merely
   individually well-formed. Most "account substitution" bugs are
   relationship failures between individually valid accounts.

Pay special attention to `remaining_accounts`, which bypass the declarative
validation Anchor generates for named fields. Every account consumed from
that list needs the same four questions answered in handler code.

Also check the negative space: accounts that should be writable but are not
(a liveness issue), accounts that are writable but never need to be (a
larger blast radius), and duplicate accounts passed in two mutable roles
at once, where the second write silently overwrites the first — Anchor
1.0 blocks that by default for mutable types that serialize on exit
(opt in with the `dup` constraint), but earlier versions and unchecked
paths need the manual check.

## 4. Reviewing CPI and PDA usage

Cross-program invocation is where a program lends its authority to another
program, so review it as a trust boundary.

- **Pin the callee.** The program account passed to a CPI must be verified
  to be the intended program — in Anchor, a typed `Program<'info, T>` field
  or an explicit key comparison. Invoking a caller-supplied program with
  your PDA's signature is arbitrary CPI, and it is critical wherever it
  appears.
- **Check signer seeds.** When a program signs for a PDA, confirm the seeds
  derive exactly the PDA that owns the assets being moved, and that the
  seeds include whatever makes the account unique (the user, the vault, the
  market). Seeds that omit the distinguishing key let one user's authority
  act on another user's state.
- **Use canonical bumps.** The bump stored at initialization should be the
  canonical bump returned by `find_program_address`, and later instructions
  should reuse the stored bump rather than accepting a caller-supplied one.
  A non-canonical bump that also lands off-curve derives a second valid,
  distinct address for the same seeds, which breaks uniqueness
  assumptions.
- **Re-read state after CPI.** A callee can mutate accounts you passed to
  it. If the handler reads balances or state after a CPI, confirm it
  reloads the account instead of trusting the pre-CPI copy, and that the
  order of operations follows checks-effects-interactions where value
  moves. Remember Anchor's deferred serialization: mutating an
  `Account<'info, T>` only writes back when the instruction returns, so
  a callee reads the old on-chain state during the CPI unless the
  handler calls `exit()` (or serializes manually) first — updating a
  field before the call is not, by itself, visible to the callee. The
  runtime also shapes the reentrancy question: indirect reentrancy
  (A→B→A) is rejected with `ReentrancyNotAllowed`, while direct
  self-recursion (A→A) is allowed, so self-CPI paths still need
  re-entry-safe state handling.
- **Mind privilege propagation.** Signer and writable privileges propagate
  through CPI; the runtime prevents escalation, but it does not prevent a
  program from handing its own privileges to the wrong callee or the wrong
  accounts.

## 5. Reviewing arithmetic and state machines

- **Checked arithmetic everywhere value moves.** Rust release builds wrap
  on overflow unless overflow checks are enabled. Anchor's workspace
  template enables them (`overflow-checks = true`) by default, and since
  Anchor 0.30 `anchor build` refuses to run when the key is missing —
  but `overflow-checks = false` still builds, and a removed key only
  drops the protection silently when the build bypasses that guard
  (for example `cargo build-sbf` directly), so check the workspace
  profile and the build path rather than assuming. Either way, additions,
  subtractions, multiplications, and casts on amounts, shares, and prices need `checked_*` operations (or
  an explicit proof the values cannot overflow) plus a decision about
  what error to return.
- **Rounding direction is a security property.** In share/asset
  conversions, exchange rates, and fee calculations, rounding should favor
  the protocol or be provably neutral, with the direction chosen per
  operation: which side of the conversion is fixed (assets in, shares
  out, assets out, shares burned) decides whether the computed side
  rounds up or down. Rounding that favors the caller, repeated many
  times, is a slow drain — especially with low-decimal, high-value
  tokens.
- **Casts deserve the same scrutiny as arithmetic.** `as` casts truncate
  silently. Amounts moving between `u64`, `u128`, and signed types, and
  values derived from account data lengths, should use checked conversions.
- **State machines must be explicit.** For each account type, enumerate the
  states (uninitialized, active, settled, closed) and the transitions each
  instruction allows. Look for instructions callable out of order,
  initialization that can run twice, settlement that can run twice, and
  terminal states that can be exited.
- **Time and slot assumptions.** If logic depends on the clock sysvar,
  check which timestamp is used, whether stale or future values are
  handled, and whether an attacker can profit by acting at a boundary.
- **Error handling.** A failed check must abort the instruction, not fall
  through to a default. Look for swallowed errors, `unwrap` on
  caller-influenced data (a denial-of-service vector), and partial updates
  before a later check can fail.

## 6. Testing

Manual review finds hypotheses; tests settle them.

- **Unit tests** for pure logic: arithmetic helpers, fee and exchange-rate
  math, and state-transition guards, including boundary values (zero, one,
  maximum, one past maximum).
- **Integration tests** against a local validator or an in-process runtime,
  covering the happy path for every instruction plus the adversarial cases
  the review identified: wrong signer, substituted accounts, wrong mint,
  reinitialization attempts, calls in the wrong state, and duplicate
  mutable accounts.
- **Fuzzing and property tests** for invariants: random instruction
  sequences with random accounts and amounts, asserting after each step
  that the invariants from the threat model still hold — value is
  conserved, only owners can withdraw, totals match the sum of parts.
  Sequence fuzzing is particularly effective on Solana because so many bugs
  need a specific ordering of individually valid instructions.
- **Regression tests** for every confirmed finding, written before the fix
  so the fix can be shown to close the hole without breaking the happy
  path.

A useful discipline: every finding in the report should be backed by a test
that fails on the audited code for the stated reason, not merely by a code
reading. If a suspected bug cannot be reproduced, that fact belongs in the
report too.

## 7. Reporting findings

A good finding lets a developer reproduce, understand, and fix the issue
without re-deriving the auditor's reasoning.

- **One issue per finding**, with a title that states the flaw and its
  location, not just its category.
- **Severity based on proven impact.** Rate what the proof of concept
  actually achieves — funds at risk, who can trigger it, what
  preconditions apply — rather than the worst imaginable outcome. State
  preconditions honestly; a bug that needs an admin mistake is a different
  severity from one any caller can trigger.
- **A runnable proof of concept** against a local environment, showing the
  state before and after: balances moved, authority changed, invariant
  broken. The PoC should use the program's real parameters and account
  layout, not a simplified stand-in.
- **Root cause and fix.** Point at the exact check that is missing or wrong,
  and recommend the smallest change that restores the invariant — typically
  a typed account, a constraint, a canonical bump, or checked arithmetic —
  rather than a redesign.
- **Scope and limitations.** State what was reviewed, at which commit, what
  was out of scope, and what testing was done. An audit report that hides
  its boundaries overstates its assurance.

## Closing note

The through-line of this methodology is simple: on Solana, the top-level
caller chooses the accounts, so the program must prove everything it
relies on.
Auditing is the systematic search for the one place where it does not.
