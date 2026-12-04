# Blast mechanics and source map

Use this reference for product education, route selection and checking whether a proposed feature exists. These are navigation and high-impact gotchas, not an executable configuration specification.

## Resolve the evidence

In the Blast workspace, find repositories through `repos/README.md`; locate that workspace map rather than assuming an installation path. Read repositories without changing their branch or files. Outside the workspace, use the corresponding GitHub repositories and public [Blast docs](https://docs.blast.fun/). Private or unavailable source limits confidence; report the gap.

Initial review: **27 October 2026**, against contracts `d2917bbb8570fb5a86f065e83c0c1fc1909dfc4a`, docs `db728d34b46ab7b4e094cf18966888f8d45613a8`, SDK `4bda8ab307783b34bfe32cf9079db748a5c2f312` and utility revision `63b6cf86c0e1a74f699610fe182b1de8d8789a14`. Launch source now lives in [blast-v2-contracts](https://github.com/interest-protocol/blast-v2-contracts), which absorbed the former `blast-v2-move` and `blast-util-contracts` repositories and regrouped packages under `sui/{launch,governance,utilities,defi,templates,testing}/`. The paths below follow that layout as of 17 November 2026. Recheck the intended revision on each advisory engagement.

| Question | Read in the owning repository |
| --- | --- |
| Product routing and trust boundaries | [blast-v2-contracts/llms.txt](https://github.com/interest-protocol/blast-v2-contracts/blob/main/llms.txt), then relevant sections of `llms/presale.txt`, `llms/launchpad.txt`, `llms/core.txt` or `llms/vault.txt`; these are large, so use headings/search to select the guide and exact APIs |
| Presale behavior and validation | `blast-v2-contracts/sui/launch/presale/sources/`: `blast_presale.move`, `config/creation_policy.move`, `config/fee_policy.move`; venue routes in `sui/launch/migrators/sources/venues/`, LP custody and holder rewards in `sui/launch/vault/sources/` |
| Curve supply, lifecycle and math | `blast-v2-contracts/sui/launch/launchpad/sources/`: `lib/constants.move`, `math/allocation.move`, `math/curve.move`, `launch/launch.move`, `config/launch_config.move`, `config/runtime_config.move` |
| Curve pool migration and fees | `blast-v2-contracts/sui/launch/migrators/sources/` (`blast_migrators.move`, `venues/`), `sui/launch/core/sources/migration/`, fee splits in `sui/launch/core/sources/accounting/fee_split.move`, and `sui/launch/vault/sources/vault.move` |
| Vesting semantics | `payout::pay_or_vest` in `blast-v2-contracts/sui/launch/core/sources/accounting/payout.move`, then the `blast_fun_vesting` dependency at `sui/utilities/vesting/sources/blast_fun_linear_vesting.move` |
| Exact numerical previews | `blast-v2-sdk/packages/presale/src/math.ts`; curve `packages/launchpad/src/{curve,economics,allocation}.ts`; verify against Move before reuse |
| Team education | `blast-v2-docs/src/content/docs/teams/{planning,fees,checklist,after-launch}.md`, `users/{allocation,claiming,safety}.md` |
| Curve education and model | Docs `src/content/docs/launchpad/{launching,tokenomics,safety}.md`, `developers/launchpad-curve.md`, `src/lib/bonding-curve.js` |
| Deployment and availability | [Contracts publication records](https://github.com/interest-protocol/blast-v2-contracts/tree/main/deployments/sui/mainnet/) (the current launch stack is `2026-11-06-canonical-launch-stack.json`; older presale records are history), each package's `Published.toml`, and docs `src/content/docs/developers/{addresses,presale-versioning}.md`, plus the intended app/release and live policy objects |

Paths in the table are relative to `repos/`. For remote source, use `https://github.com/interest-protocol/<repository>/blob/<revision>/<path>`. `blast-v2-contracts` is public; `blast-v2-docs` is not, so read the published [Blast docs](https://docs.blast.fun/) instead of its source when you are outside the Blast team.

Move and tests establish behavior; publication records establish which behavior was published; actual objects and completed events establish state. Docs and generated guides explain those facts. When prose disagrees with source, follow the concrete source and describe the discrepancy. Never combine a historical package address with a newer ABI or policy from another release.

The canonical launch stack (admin, partners, core, vault, launchpad, presale, migrators) was published to mainnet on 6 November 2026; its record lists release gates still open at publication (final audit, live venue route evidence, SDK/backend/indexer cutover, multisig unpause), and launchpad and presale were published paused. Older presale records in the same folder cover earlier publications with different authority/ABI and admission settings. Copying source does not deploy, upgrade or move on-chain objects. Check the record, the live pause state and policy objects before advertising any flow as available. Resolve live fees and quote/venue admission only when implementation readiness matters; conceptual planning can use explicit assumptions.

## Presale branch

- A new zero-current-supply coin is supplied; the presale mints and seals its chosen full supply. Current code requires registered, confirmed-unregulated sale currency. Fixed or burn-only supply cannot mint additional rewards later. A failed sale leaves that minted supply locked; the same coin cannot simply retry.
- Buyers commit during a window. Successful overflow sales use one proportional fill and refund overflow when claimed after migration. A hard cap limits accepted commitments while active; excess input returns immediately. A later hard cap preserves earlier overflow. The no-cap phase lifts wallet caps and has separate eligibility rules.
- Token shares cover buyers, pool, Blast and recipients. The successful **target**, not all commitments, funds raise recipients, Blast and the pool. Before opening, Blast's fee changes can shift buyer tokens or pool quote; reread terms at opening.
- Underfunding becomes refundable through settlement. A funded but unmigrated sale can be cancelled by anyone at its liquidity deadline; the liquidity window is at least seven days. Settlement, cancellation, migration and claims require submitted transactions. The team has no general discretionary cancellation/refund button.
- Current validation permits up to 64 distinct recipients per token/raise list, 16 fee recipients and 65,536 participants. Open eligibility has a minimum/participant reachability check; verify exact admission rather than merely summing wallet caps. Treat wallet limits as address limits, not proof of unique humans.
- Buyer tokens can vest under one optional common set of terms, **starting at each claim**. Token/quote recipient schedules start **at migration**. These presale schedules are funded, fixed-beneficiary and irrevocable. Overflow refunds pay immediately. LP-fee shares cannot vest.
- Native buyer terms do not provide a separate upfront-unlock percentage. Per-list recipient addresses must be distinct; duplicating one wallet for immediate and vested portions fails. Describe a different distribution arrangement as extra integration work until verified.
- Current source has Cetus, Bluefin and native Aftermath routes, each subject to release admission. LP fees split after Blast's cut; the holder allocation's quote funds administered rounds, while its sale-token part goes to Blast. Follow presale vault rules for LP custody, residual claims and reward deadlines.

## Bonding-curve branch

- Generated supply is **one billion whole tokens** at admitted decimals; it is not an arbitrary supply input. Curve inventory, separately reserved LP tokens, Blast and project allocations total the original supply. Quote allocations split the **final real reserve**.
- Buys and sells change price against virtual quote plus real quote. Virtual quote is a pricing parameter, never spendable liquidity. Trade fees are tracked separately; sells can reduce real quote and graduation progress. A sell needs real backing even when the displayed virtual-reserve formula quotes a larger output.
- The target is **net real quote reserve**, not gross volume or a valuation. Reaching it closes ordinary curve trading into `MigrationReady`; a migration transaction must still seed the DEX. At graduation, unused curve inventory and pending sell burn are disposed of according to supply mode. Offered inventory is not all sold supply.
- There is no expiry or target-miss refund. If trading never reaches the target, migration allocations remain unavailable. Live sellers receive only executable curve proceeds; they do not redeem their original payment at a guaranteed price.
- Optional opening rounds pool bids for 60–300 seconds, execute one curve buy and distribute its output/refund proportionally. Bids cannot be withdrawn. This does not add presale cancellation or vesting.
- Allocation recipients receive tokens/quote at migration; the current allocation type has **no native vesting terms**. A separate vester may be possible, but requires an actually funded and verified composition. An unfunded promise or later voluntary transfer is not enforced launch vesting.
- LP assets and fee routing belong to the migrators package, with creator, auto-LP, rewards, burn and extra-recipient routes after Blast's share. These mechanisms and their authority differ from presale holder rewards. The current fee-capability holder can change future LP splits under settlement rules.

## Trust and fee language

Separate creation/gas costs, one-time token/quote allocations, curve trade fees, DEX fees, Blast's LP-fee share, and any app fee. A split of collected fees is not a fee on all trading volume. Source initialization or a docs target rate is not a live policy reading.

Explain custody using the intended release: Cetus burn proofs, vault-held positions and compatible upgrades have different properties. “No current withdrawal entrypoint” does not imply an irrevocable guarantee for an upgradeable package. Presale upgrade permissions differ across historical and versioned publications. Metadata authority, fee authority and token minting authority are separate. Claim only the controls the checked release actually enforces.
