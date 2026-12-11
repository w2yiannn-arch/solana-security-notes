# Anchor Audit Checklist

A checkbox checklist for reviewing Anchor programs, organized by category.
Work through it per instruction: most items only make sense in the context
of a specific accounts struct and handler. Each item is phrased as something
to confirm, with a short note on why it matters.

## Signer checks

- [ ] Every authority the instruction acts for is a `Signer<'info>` (or has
  the `signer` constraint) — a stored key compared to a passed-in key is
  not authorization, because anyone can pass the real authority's public
  key without its private key.
- [ ] Admin and privileged instructions require the specific admin signer,
  not merely *a* signer — otherwise any user can call them.
- [ ] `has_one = authority` is paired with a signer check on that authority
  — `has_one` proves the key matches the stored field, not that it signed.
- [ ] No instruction relies on the fee payer being the authority — the
  payer and the authorized actor are different roles and may be different
  keys.
- [ ] PDA "signatures" via CPI use seeds that derive the intended PDA —
  the runtime only lets a program sign for its own PDAs, but the wrong
  seeds sign for the wrong account.

## Owner and type checks

- [ ] State accounts use `Account<'info, T>` so Anchor verifies the owning
  program and the discriminator — raw `AccountInfo` accepts forged data
  from an account the attacker controls.
- [ ] Every `UncheckedAccount` has a `/// CHECK:` comment that actually
  justifies skipping validation, and the handler performs the manual checks
  the comment promises — the comment is a flag for review, not a proof.
- [ ] Token accounts use `Account<'info, TokenAccount>` (or the interface
  equivalent) rather than manual unpacking — manual unpacking without an
  owner check reads attacker-written bytes as a balance.
- [ ] Mint accounts use `Account<'info, Mint>` and are bound to the expected
  mint — accepting any mint lets a worthless token stand in for a valuable
  one.
- [ ] Accounts read through `remaining_accounts` get the same owner, type,
  and relationship checks as named fields — Anchor generates no validation
  for them.
- [ ] Deserialization cannot confuse two account types — distinct
  discriminators (or an explicit type tag checked after loading) prevent
  type cosplay between similarly shaped structs. The default Anchor
  discriminator is 8 bytes derived from the struct name, so same-named
  structs and different instantiations of a generic struct share it;
  since Anchor 0.31 it can be overridden (including to 1 byte), and
  `Account<'info, TokenAccount>` / `Account<'info, Mint>` check no Anchor
  discriminator at all — SPL token/mint accounts have none, so owner and
  layout checks carry the weight there.

## PDA seeds and bumps

- [ ] PDA constraints (`seeds = [...]`, `bump`) are present wherever an
  instruction must act on one specific derived account — without them, any
  account of the right type can be substituted.
- [ ] Seeds include every distinguishing key (user, vault, market, mint) —
  seeds that omit the distinguishing key make different users share one
  authority account.
- [ ] Seed components cannot collide across boundaries — variable-length
  seeds placed next to each other can be repartitioned to derive the same
  address for different logical inputs.
- [ ] The bump is canonical: derived with `find_program_address` at
  initialization, stored on the account, and reused via `bump = account.bump`
  — a caller-supplied or non-canonical bump creates a second valid
  address for the same seeds when that bump also lands off-curve (an
  on-curve result is not a usable PDA at all).
- [ ] Seed values are bound to validated state or to a signer/authority
  the instruction has already proven — a seed taken from an argument is
  fine when it is bound that way (for example, the authority's key), but
  an unbound argument seed lets the caller choose which account the
  program treats as canonical, or squat another user's namespace.
- [ ] `create_program_address` results are compared against the passed
  account key wherever derivation is done manually — deriving an address
  and never comparing it proves nothing.

## Initialization and reinitialization

- [ ] Accounts are created with `init` (not `init_if_needed`) unless there
  is a specific, reviewed reason — `init_if_needed` is dangerous when the
  handler then writes authority or other fields unconditionally, because
  re-running it on a live account can overwrite them; with a guard that
  proves the account was fresh or already the caller's, it can be safe.
  Note `init` itself can still initialize an existing empty,
  system-owned account (including a pre-funded PDA); it fails on an
  account that is already initialized.
- [ ] Where `init_if_needed` is used, the handler proves the account was
  uninitialized or already belongs to the caller before writing authority
  fields.
- [ ] Initialization sets every field, including authority, bump, and state
  flags — a field left at its zero value may be a valid-looking default an
  attacker can exploit.
- [ ] The payer, space, and rent handling in `init` are correct — too
  little space does not silently truncate state; serialization on exit
  fails and the instruction errors (and growth past the allocated size
  is bricked until a `realloc`). The payer only funds rent; squatting is
  a risk when the stored authority/owner is taken from whoever creates
  (or pays for) the account, or the address is not bound to the intended
  owner, so the first creator becomes the authority or blocks the real
  owner's setup. A third party merely paying rent for an account whose
  seeds and authority are bound to the intended owner is harmless.
- [ ] An account cannot be initialized twice through a second instruction
  that lacks the `init` constraint but writes the same fields.
- [ ] Account size calculations include the discriminator (8 bytes by
  default; the actual length — for example 1 byte — when a custom
  discriminator is set since Anchor 0.31) and bound
  variable-length data (`Vec`, `String`) — unbounded growth breaks rent
  assumptions. Closing does not depend on size, but growth does:
  `realloc` can add at most 10,240 bytes per instruction and an account
  caps at 10 MiB, so reaching a large size takes staged resizes and
  rent top-ups, and growth past the cap is impossible.

## Account constraints and relationships

- [ ] `has_one` binds stored authority/mint/vault fields to the accounts
  passed in — individually valid accounts that do not belong together are
  the classic substitution bug.
- [ ] `constraint = ...` expressions check the relationships Anchor cannot
  infer, and their error cases are reachable and tested.
- [ ] `address = ...` pins well-known accounts (config, treasury, program
  accounts) to their expected keys.
- [ ] Mutable accounts are marked `mut`, and read-only accounts are not —
  an unnecessarily writable account widens what a CPI or a duplicate-account
  trick can change.
- [ ] The same account cannot be passed twice in two mutable roles unless
  the handler is written for it — the second role's write can overwrite the
  first and double-count value. Since Anchor 1.0 this is blocked by
  default for mutable account types that serialize on exit, with the
  `dup` constraint as the explicit opt-in; before 1.0, and for unchecked
  or `remaining_accounts` paths the guard does not cover, the check is
  manual.
- [ ] `close = destination` sends lamports to an account the closer is
  entitled to, and closing is restricted to the right authority — a
  permissionless close is a griefing and fund-redirection vector.
- [ ] A closed account's old data cannot be revived within the same
  transaction — modern Anchor's `close` drains the lamports, reassigns
  the account to the System Program, and truncates its data to zero
  length (`realloc(0)`), but manual lamport draining alone leaves the
  owner and data intact for a later instruction in the same transaction
  to reuse. Closing is not deletion of the address, though: the closed
  PDA (system-owned, 0 lamports, 0 bytes) can be initialized again at
  the same address with the same seeds and fresh state, so if a closed
  receipt was the only record of a one-time fact such as a claim, the
  user can claim again — keep one-time facts in a tombstone account
  that is never closed.
- [ ] `realloc` usage zeroes new space where required and re-checks rent —
  ordinary growth is zero-initialized, so stale bytes are a risk
  specifically when an account is shrunk and then grown again within
  the same call, where the regrown space can expose the old bytes
  unless `realloc::zero = true` (or manual zeroing) is used; regrown
  bytes read as meaningful state are the bug.

## CPI

- [ ] Every CPI target is a typed `Program<'info, T>` or explicitly
  key-checked — invoking a caller-supplied program is arbitrary CPI,
  critical when the call carries a PDA signature.
- [ ] CPI account lists pass exactly the accounts the callee should touch,
  with no extra writable or signer privileges — privileges propagate, and
  extras are authority handed away.
- [ ] Signer seeds for PDA-signed CPIs derive the PDA that owns the assets
  being moved, including all distinguishing seeds.
- [ ] State read after a CPI is reloaded (`reload()`) rather than taken
  from the pre-CPI copy — the callee may have changed balances or fields.
- [ ] Value-moving CPIs follow checks-effects-interactions: state is
  updated (or marked settled) before the external call where re-entry or
  repeated settlement is a concern. Note the serialization is deferred:
  an `Account<'info, T>` mutation is only written back when the
  instruction returns, so during the CPI the callee still sees the old
  on-chain state unless the handler calls `exit()` (or serializes
  manually) before the call — do that when the callee must observe the
  new state. The runtime forbids indirect reentrancy (A→B→A fails with
  `ReentrancyNotAllowed`) but allows direct self-recursion (A→A), so a
  program that CPIs into itself must still be safe against re-entry.
- [ ] CPI failure is atomic: if the callee returns an error, the whole
  transaction fails and control never returns to the caller — there is
  no try/catch. Still propagate the `Result` with `?` rather than
  discarding it, so pre-invoke errors (e.g. account borrow failures)
  cannot be silently ignored, and never record a transfer as done
  before the CPI that performs it.
- [ ] Return data from CPI, if used, is validated for length and content —
  it is produced by the callee and is only as trustworthy as the callee
  check that preceded it.

## Token accounts and mint validation

- [ ] Token account constraints bind the mint (`token::mint = ...`) and the
  authority (`token::authority = ...`) — a token account for the wrong mint
  or owner must be rejected before any transfer.
- [ ] Associated token accounts are derived and checked with
  `associated_token::mint` and `associated_token::authority` where the
  design expects an ATA — otherwise any token account can be substituted
  for the canonical one.
- [ ] The token program account is the real SPL Token (or Token-2022)
  program, via `Program<'info, Token>` / `Interface<'info, TokenInterface>`
  — a fake token program makes transfers that move nothing while the
  program records them as done.
- [ ] Mint decimals are taken from the validated mint account, not from
  arguments or assumptions — decimal mismatches scale amounts by orders of
  magnitude.
- [ ] Token-2022 extensions relevant to the design (transfer fees, hooks,
  confidential balances) are considered where Token-2022 mints are
  accepted — extensions change what a transfer actually delivers.
- [ ] Vault token accounts are owned by the intended PDA authority, and
  that authority can only sign through the program's own instructions.
- [ ] Freeze authority and mint authority on accepted mints are understood
  — a mint whose authority can freeze or inflate at will is a trust
  assumption that should be explicit.

## Arithmetic

- [ ] Amount, share, price, and fee math uses `checked_add`,
  `checked_sub`, `checked_mul`, and `checked_div` (or wider intermediates
  with checked conversion back) — Rust release builds wrap silently on
  overflow unless overflow checks are enabled in the profile. Anchor's
  workspace template sets `overflow-checks = true` by default, but that
  protection is gone if the key is set to `false`, or removed and the
  program is then built outside the `anchor build` guard (for example
  with `cargo build-sbf` directly, or an older Anchor) — since Anchor
  0.30, `anchor build` itself refuses to run when the key is missing,
  so removal alone does not silently drop the protection.
- [ ] `overflow-checks = true` is present in the workspace root release
  profile, as a second line of defense — since Anchor 0.30,
  `anchor build` refuses to run when the key is missing, but
  `overflow-checks = false` still builds, so verify the value, not just
  the key's presence.
- [ ] Rounding in conversions favors the protocol or is provably neutral,
  with the direction chosen per operation (which side of the conversion
  is fixed decides whether the computed side rounds up or down) —
  caller-favorable rounding, repeated, drains value one unit at a time.
- [ ] Division by zero is impossible or handled — denominators derived from
  state (total shares, total liquidity) can be zero in edge states.
- [ ] `as` casts between integer widths are replaced with checked
  conversions (`try_from`) wherever the value is caller- or state-derived —
  casts truncate without error.
- [ ] Signed/unsigned conversions are checked — a negative intermediate
  becoming a huge unsigned amount is a classic accounting break.
- [ ] Zero-amount and dust-amount operations behave sensibly — they must
  not mint shares, settle escrows, or bypass minimums.

## Sysvars and runtime data

- [ ] Sysvar accounts (clock, rent, instructions) are the real sysvars —
  typed `Sysvar<'info, Clock>` fields or address checks, never an
  unchecked account whose bytes the caller wrote.
- [ ] Instruction introspection, if used, uses the checked loader that
  verifies the instructions sysvar address — reading a forged sysvar was
  the root cause of a major bridge exploit.
- [ ] Clock-based logic handles stale, future, and boundary timestamps, and
  does not assume slots advance at a fixed wall-clock rate.
- [ ] Rent calculations use current rent parameters rather than hard-coded
  lamport amounts that age badly.

## State machine and business logic

- [ ] Every instruction checks the account is in a state where the
  transition is legal (active, not settled, not paused) — out-of-order
  calls are a standard attack.
- [ ] Terminal transitions (settle, claim, close) can happen at most once,
  enforced by state, not by balance happenstance.
- [ ] Pause and emergency controls, if present, actually gate the
  value-moving instructions and can only be toggled by the intended
  authority.
- [ ] Admin parameter changes are bounded (fee caps, rate limits) so a
  compromised or mistaken admin cannot instantly drain users.
- [ ] Events are emitted for value-moving actions with enough detail to
  reconstruct accounting off-chain — missing events are an observability
  and dispute-resolution problem.

## Upgrade authority and deployment

- [ ] The upgrade authority is held by a multisig or governance process, or
  the program is immutable — a single hot key that can replace the program
  is a single point of total compromise.
- [ ] `declare_id!` matches the deployed program ID, and the IDL published
  to clients matches the deployed program — mismatches break clients and
  can misdirect integrations.
- [ ] Deployment and upgrade procedures verify the binary hash against the
  audited source build before upgrading.
- [ ] Program-derived addresses that custody funds are not also used as
  upgrade or admin authorities in ways that confuse the trust model.
- [ ] Dependencies (`anchor-lang`, `anchor-spl`, Solana crates) are pinned
  to reviewed versions, and known advisories against those versions have
  been checked — framework bugs become program bugs.
- [ ] The workspace builds reproducibly and tests pass from a clean
  checkout, so the audited artifact is the artifact that ships.
