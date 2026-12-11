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
  type cosplay between similarly shaped structs.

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
  — a caller-supplied or non-canonical bump creates a second valid address
  for the same seeds.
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
  little space truncates state. The payer only funds rent; squatting is
  a risk when the stored authority/owner is taken from whoever creates
  (or pays for) the account, or the address is not bound to the intended
  owner, so the first creator becomes the authority or blocks the real
  owner's setup. A third party merely paying rent for an account whose
  seeds and authority are bound to the intended owner is harmless.
- [ ] An account cannot be initialized twice through a second instruction
  that lacks the `init` constraint but writes the same fields.
- [ ] Account size calculations include the 8-byte discriminator and bound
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
  first and double-count value.
- [ ] `close = destination` sends lamports to an account the closer is
  entitled to, and closing is restricted to the right authority — a
  permissionless close is a griefing and fund-redirection vector.
- [ ] Closed accounts cannot be revived within the same transaction —
  modern Anchor's `close` drains the lamports, reassigns the account to
  the System Program, and truncates its data to zero length
  (`realloc(0)`), but manual lamport draining alone leaves the owner and
  data intact for a later instruction in the same transaction to reuse.
- [ ] `realloc` usage zeroes new space where required and re-checks rent —
  stale bytes in grown space can be read as meaningful state.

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
  repeated settlement is a concern.
- [ ] CPI results and errors are propagated, not swallowed — continuing
  after a failed transfer while recording it as successful corrupts
  accounting.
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
  protection is gone if the key is removed, set to `false`, or the
  project was not built from the template.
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
