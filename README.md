# XDRCheck

[![full CI](https://github.com/tolgayayci/xdrcheck/actions/workflows/full.yml/badge.svg)](https://github.com/tolgayayci/xdrcheck/actions/workflows/full.yml)
[![release 30.0.0](https://img.shields.io/badge/release-30.0.0-green)](https://github.com/tolgayayci/xdrcheck/releases)
[![licence: Apache-2.0](https://img.shields.io/badge/licence-Apache--2.0-blue)](LICENSE)
[![protocol 30](https://img.shields.io/badge/stellar--core-30.0.0-black)](pins.toml)

**Find the bugs mainnet hasn't triggered yet.** XDRCheck is a test kit for software that reads the Stellar ledger:
SDKs, indexers and data pipelines. It runs rare but valid ledger data, emitted by a real stellar-core, through your
code and tells you which entry it gets wrong, what the ledger holds, what your code did, and the command that
reproduces it.

[Website](https://xdrcheck.dev) · [Docs](https://docs.xdrcheck.dev) · [Quickstart](#quickstart) ·
[Use it](#use-it-in-your-project) · [What it found](#what-it-found) · [Proof](#how-we-know-it-works)

## Quickstart

No build, no Docker, no keys. On Linux (x86-64; use `linux-arm64` on ARM), this downloads release 30.0.0, checks
it against `SHA256SUMS`, and replays the whole corpus through a demo indexer that skips failed transactions:

```sh
v=30.0.0; base=https://github.com/tolgayayci/xdrcheck/releases/download/v$v
curl -fsSL --remote-name-all $base/SHA256SUMS $base/xdrcheck-$v.tar.gz $base/xdrcheck-$v-linux-amd64.tar.gz
sha256sum -c --ignore-missing SHA256SUMS && tar xzf xdrcheck-$v.tar.gz && tar xzf xdrcheck-$v-linux-amd64.tar.gz
export PATH="$PWD/xdrcheck-$v-linux-amd64/bin:$PATH" && cd xdrcheck-$v
xdrcheck replay --adapter demo --target-version demo --input sep54-dir --report demo-report
```

```text
xdrcheck replay: 709 rows: dropped·silent 299, not_applicable 5, pass 405. Failing: 299. …
xdrcheck replay: each failure, with what the ledger holds, what the indexer held and the command that reproduces it: demo-report/REPORT.md
```

The download (about 400 MB) takes seconds and the replay about 10 seconds. `demo-report/REPORT.md` explains
each failure. The first one, shortened:

````markdown
### `cap-0015/fee-bump-inner-failed` (pubnet): dropped·silent

- Ledger: 34861066 (single unit)
- receipt: ledger 34861066: 232 transactions — missing: the reader counted fewer (transactions expected `232`, observed `74`)
- transaction 0 74b132b4… successful=false — missing: no transaction with this hash
- Reproduce:

  ```sh
  xdrcheck replay --adapter demo --target-version demo --entries cap-0015/fee-bump-inner-failed --network pubnet --input sep54-dir
  ```
````

The demo indexer skips failed transactions, so it stored 74 of the ledger's 232 and went on without an error.
Swap `--adapter demo` for `--adapter minimal`, the template without the bug, and nothing fails.

## Use it in your project

| You work on | Use | You get | Guide |
|---|---|---|---|
| a Stellar SDK | the corpus in your own tests | every entry your decoder rejects, misreads or re-encodes to different bytes | [SDK maintainers](https://docs.xdrcheck.dev/start/for-sdk-maintainers) |
| an indexer, in any language | `xdrcheck replay` and an adapter | every entry your indexer mishandles, drops or halts on | [indexer authors](https://docs.xdrcheck.dev/start/for-indexers) |
| Go ingestion code | `xdrlint` | each line that trusts an unvalidated field, recurses without a cap, or takes participants from the envelope | [lint Go code](https://docs.xdrcheck.dev/guides/lint-go) |

### SDK maintainers

Copy the recipe for your language from [`examples/sdk-ci/`](examples/sdk-ci) (Go, Rust, Python, JavaScript) into
your SDK's repository. It decodes every entry with your SDK, checks that re-encoding gives back the same bytes
(and, where your SDK has SEP-51 JSON, the expected value), and compares the result with a committed
`expected-failures.txt`. CI fails on any new failure, and on a listed one that starts passing. The corpus is a
pinned release archive, checked against its line in the release's `SHA256SUMS`:

```yaml
- env:
    CORPUS_SHA256: ddf83e675c50f19b6d69b5de9aa06e0d2a0d41bac712f8b7e6bf6771345a8e55   # xdrcheck-30.0.0.tar.gz
  run: |
    curl -fsSL -o corpus.tar.gz https://github.com/tolgayayci/xdrcheck/releases/download/v30.0.0/xdrcheck-30.0.0.tar.gz
    echo "$CORPUS_SHA256  corpus.tar.gz" | sha256sum -c
    echo "XDRCHECK_CORPUS=$PWD/corpus.tar.gz" >> "$GITHUB_ENV"
- run: cd xdrcheck && go test ./...   # or cargo test, unittest, xdrcheck-corpus-run --sdk .
```

Against the pinned releases, go-stellar-sdk v0.9.0 and js-stellar-sdk 17.4.0 pass every entry. rs-stellar-xdr
30.0.0 and py-stellar-base 17.0.1 each list one failure: a bool encoded as 2 is accepted. Details:
[docs/use-in-sdk-ci.md](docs/use-in-sdk-ci.md).

### Indexer authors

An **adapter** is a small program (the Go template is about 200 lines) that starts your indexer, lets
`xdrcheck replay` feed it ledgers, and reports what it stored. The harness serves the ledgers as a Galexie data
lake or a mock `getLedgers` RPC, so your indexer runs unmodified. It speaks JSON over stdin and stdout, so it can
be written in any language. Start from [`go/adapters/minimal`](go/adapters/minimal/README.md) or
[`examples/adapter-ts`](examples/adapter-ts/README.md), then run it in CI:

```yaml
- uses: tolgayayci/xdrcheck@v30.0.0
  with:
    mode: replay                 # conform for SDK releases, lint for xdrlint
    corpus-version: 30.0.0
    adapter: ./my-adapter
    expected-failures: .xdrcheck/replay.failures
```

Every failure in the job summary comes with the command that replays that entry alone. All inputs and a full
workflow per mode: [docs/github-action.md](docs/github-action.md).

### Go ingestion code

`xdrlint` is in the same release, for Linux and macOS. It has 22 rules for three mistakes: trusting a field
stellar-core never validates, recursing into authorization trees or nested values without a depth or size cap,
and taking a transaction's participants from the envelope instead of the meta. It outputs SARIF for code scanning:

```sh
xdrlint ./...      # from your module's root
```

Rules and suppressions: [lint/README.md](lint/README.md). For indexers in other languages, the
[hardening guide](guide/README.md) has the same checks as a checklist.

## What it found

We ran the kit against the Stellar SDKs and SDF's indexers (wallet-backend, stellar-etl, Horizon).
Upstream states as of 2026-12-06:

| 48 issues filed | 11 fixed upstream | 3 fixes awaiting merge | 34 open |
|---|---|---|---|
| in 10 projects | rs-stellar-xdr 4, py-stellar-base 3, js-stellar-sdk 2, wallet-backend 1, java-stellar-sdk 1 | wallet-backend | each with the entry that reproduces it |

**Fixed upstream (11):**

| Project | Issue | What was wrong | Closed |
|---|---|---|---|
| js-stellar-sdk | [#1901](https://github.com/stellar/js-stellar-sdk/issues/1901) | A real stellar-core 30 ledger could not be decoded: a valid authorization tree hit the recursion limit | 25 Nov |
| rs-stellar-xdr | [#622](https://github.com/stellar/rs-stellar-xdr/issues/622) | A bool encoded as 2 decoded as `false`; stellar-core reads the same bytes as `true` | 19 Nov |
| wallet-backend | [#830](https://github.com/stellar/wallet-backend/issues/830) | Operations of a failed transaction were stored as successful | 3 Dec |
| rs-stellar-xdr | [#623](https://github.com/stellar/rs-stellar-xdr/issues/623) | With no limits set, decoding allocated up to 4 GiB per length prefix before reading the bytes | 2 Dec |
| js-stellar-sdk | [#1905](https://github.com/stellar/js-stellar-sdk/issues/1905) | `scValToNative` and `humanizeEvents` dropped the error type of every non-contract error | 26 Nov |
| rs-stellar-xdr | [#625](https://github.com/stellar/rs-stellar-xdr/issues/625) | 64-bit integers serialized as JSON numbers, diverging from SEP-51 | 20 Nov |
| rs-stellar-xdr | [#626](https://github.com/stellar/rs-stellar-xdr/issues/626) | JSON schema references were not encoded, so strict validators rejected the schemas (fixed with the maintainers' own issue) | 19 Nov |
| py-stellar-base | [#1258](https://github.com/StellarCN/py-stellar-base/issues/1258) | StrKey accepted a signed-payload key with non-zero padding (our pull request) | 14 Nov |
| py-stellar-base | [#1256](https://github.com/StellarCN/py-stellar-base/issues/1256) | An empty or 65-byte signed payload was encoded into a key the SDK itself could not decode | 16 Nov |
| py-stellar-base | [#1278](https://github.com/StellarCN/py-stellar-base/issues/1278) | `get_ledger_entries` dropped `extXdr`, so an entry's sponsor could not be read | 20 Nov |
| java-stellar-sdk | [#834](https://github.com/lightsail-network/java-stellar-sdk/issues/834) | The SEP-45 challenge parser threw the wrong exception for malformed input | 20 Nov |

**Fix awaiting merge (3):** one maintainer pull request covers wallet-backend
[#809](https://github.com/stellar/wallet-backend/issues/809), [#824](https://github.com/stellar/wallet-backend/issues/824)
and [#829](https://github.com/stellar/wallet-backend/issues/829): SEP-41 tokens never tracked when their parameter
names differ, a negative balance after a token upgrade, and a token lost after a `MuxedAddress` upgrade.

Three more were reported privately to SDF and stay closed until the fixes ship. Each finding has a record in
[`findings/`](findings/README.md) with its severity, CAP, component and minimal reproducing entry. When a defect
turns up in one SDK, the same entry is run in the others ([siblings](findings/SIBLINGS.md)).

<details>
<summary>All 48 issues, by project, with severity and state</summary>

**wallet-backend** (12)

| Issue | Severity | What breaks | State |
|---|---|---|---|
| [#804](https://github.com/stellar/wallet-backend/issues/804) | medium | An account created by a native Stellar Asset Contract transfer produces no account_created | open |
| [#805](https://github.com/stellar/wallet-backend/issues/805) | medium | A pre-authorized-transaction signer removed by a failed transaction produces no signer_removed | open |
| [#806](https://github.com/stellar/wallet-backend/issues/806) | low | Contracts deployed by a factory contract get no ACCOUNT CREATE state change | open |
| [#809](https://github.com/stellar/wallet-backend/issues/809) | medium | SEP-41 classifier requires wallet-backend's exact parameter names, so tokens written to the SEP-41 interface are never tracked | fix PR open by the maintainers |
| [#811](https://github.com/stellar/wallet-backend/issues/811) | low | AllowTrust that moves a trustline between authorized and authorized-to-maintain-liabilities records no CLEAR of the old flag | open |
| [#824](https://github.com/stellar/wallet-backend/issues/824) | medium | SEP-41 balances are running sums of four event names, so a token that used other event names before a WASM upgrade is served a negative balance | fix PR open by the maintainers |
| [#825](https://github.com/stellar/wallet-backend/issues/825) | low | Signer weights above 32,767 wrap when stored as signer_weight_old / signer_weight_new (int16) | open |
| [#831](https://github.com/stellar/wallet-backend/issues/831) | low | A pool-share trustline removed by an AllowTrust or SetTrustLineFlags revocation gets no TRUSTLINE REMOVE state change | open |
| [#829](https://github.com/stellar/wallet-backend/issues/829) | medium | A tracked SEP-41 token that upgrades to a WASM whose transfer takes to: MuxedAddress is no longer indexed, and its old balances keep being served | fix PR open by the maintainers |
| [#830](https://github.com/stellar/wallet-backend/issues/830) | medium | operations.successful is true for operations of a failed transaction that stellar-core rolled back | **fixed** |
| [#832](https://github.com/stellar/wallet-backend/issues/832) | low | TRUSTLINE, SIGNATURE_THRESHOLD and DATA_ENTRY UPDATE rows are written for operations that leave the entry unchanged | open |
| [#833](https://github.com/stellar/wallet-backend/issues/833) | low | Entry changes made by a ledger upgrade (upgradesProcessing) are never indexed, so a base-reserve increase leaves stale num_subentries and liabilities | open |

**Horizon** (3)

| Issue | Severity | What breaks | State |
|---|---|---|---|
| [#259](https://github.com/stellar/stellar-horizon/issues/259) | low | Transaction participants from operation meta are never recorded: participantsForMeta reads only the TransactionMeta v0 arm | open |
| [#266](https://github.com/stellar/stellar-horizon/issues/266) | medium | A revocation that redeems pool shares from several liquidity pools gets one liquidity_pool_revoked effect, which can cite another pool's claimable balance | open |
| [#267](https://github.com/stellar/stellar-horizon/issues/267) | low | A pool-share trustline removed by an AllowTrust or SetTrustLineFlags revocation gets no trustline_removed effect | open |

**stellar-etl** (2)

| Issue | Severity | What breaks | State |
|---|---|---|---|
| [#504](https://github.com/stellar/stellar-etl/issues/504) | low | A text memo is written into the JSON export without a UTF-8 check (invalid bytes become U+FFFD) | open |
| [#511](https://github.com/stellar/stellar-etl/issues/511) | low | export_ledger_transaction drops PostTxApplyFeeChanges, so Soroban fee refunds (P23+) are missing from the row | open |

**go-stellar-sdk** (13)

| Issue | Severity | What breaks | State |
|---|---|---|---|
| [#6042](https://github.com/stellar/go-stellar-sdk/issues/6042) | medium | strkey.Decode with the claimable-balance version byte accepts an unknown type byte | open |
| [#6043](https://github.com/stellar/go-stellar-sdk/issues/6043) | medium | support/contractevents rejects CAP-67 three-topic SAC mint and clawback events, so consumers such as stellar-etl write no effect for them | open |
| [#6044](https://github.com/stellar/go-stellar-sdk/issues/6044) | medium | The token transfer processor credits the admin, not the recipient, of a legacy custom-token mint event | open |
| [#6045](https://github.com/stellar/go-stellar-sdk/issues/6045) | low | txnbuild: TransactionFromXDR drops SorobanTransactionData from ExtendFootprintTtl and RestoreFootprint operations | open |
| [#6051](https://github.com/stellar/go-stellar-sdk/issues/6051) | low | txnbuild: NewFeeBumpTransaction refuses a parsed Soroban inner transaction unless the base fee also covers its resource fee | open |
| [#6052](https://github.com/stellar/go-stellar-sdk/issues/6052) | low | txnbuild: time bounds above 2^63-1 parse as negative values, so a valid transaction cannot be rebuilt | open |
| [#6053](https://github.com/stellar/go-stellar-sdk/issues/6053) | medium | ingest: Soroban fee accessors and ledger.SorobanFeeWrite1Kb return (0, false) for protocol 23+ meta (only TransactionMeta v3 / LedgerCloseMeta v1 are read) | open |
| [#6054](https://github.com/stellar/go-stellar-sdk/issues/6054) | low | ingest: footprint helpers give up at the first footprint key of another type, and panic on classic transactions | open |
| [#6055](https://github.com/stellar/go-stellar-sdk/issues/6055) | low | ingest: ChangeCompactor writes the merged TTL back into the caller's LedgerCloseMeta when two transactions extend the same TTL entry | open |
| [#6056](https://github.com/stellar/go-stellar-sdk/issues/6056) | low | ingest: SorobanInclusionFeeCharged / InclusionFeeCharged return minus the resource fee when the fee account is a muxed account | open |
| [#6057](https://github.com/stellar/go-stellar-sdk/issues/6057) | low | txnbuild: NewFeeBumpTransaction with a v0 inner transaction returns a fee bump whose inner transaction is nil, so Base64 () and Hash () panic | open |
| [#6058](https://github.com/stellar/go-stellar-sdk/issues/6058) | low | processors/token_transfer: NewEventsProcessor drops the issuer burn when a revocation redeems pool shares and the other asset's amount rounds to 0 | open |
| [#6060](https://github.com/stellar/go-stellar-sdk/issues/6060) | low | ingest: FeesFromTxParts counts a failed Soroban transaction as a classic fee when core runs without EMIT_SOROBAN_TRANSACTION_META_EXT_V1 | open |

**js-stellar-sdk** (8)

| Issue | Severity | What breaks | State |
|---|---|---|---|
| [#1899](https://github.com/stellar/js-stellar-sdk/issues/1899) | medium | StrKey.encodeSignedPayload encodes a signed payload outside 1 to 64 bytes (empty or 65 bytes) | open |
| [#1901](https://github.com/stellar/js-stellar-sdk/issues/1901) | low | LedgerCloseMetaBatch.fromXDR refuses a valid ledger whose failed transaction carries an authorization tree at the network's maximum depth | **fixed** |
| [#1904](https://github.com/stellar/js-stellar-sdk/issues/1904) | medium | Transaction drops an explicit minSeqNum of 0; cloneFrom and assembleTransaction rebuild the transaction without it | open |
| [#1905](https://github.com/stellar/js-stellar-sdk/issues/1905) | low | scValToNative and humanizeEvents drop the ScErrorType of every non-contract error | **fixed** |
| [#1911](https://github.com/stellar/js-stellar-sdk/issues/1911) | low | buildFeeBumpTransaction throws "Inner transaction must have time bounds" for a v0 transaction without time bounds | open |
| [#1912](https://github.com/stellar/js-stellar-sdk/issues/1912) | medium | contract.Spec decodes a struct map by entry position instead of by key: a missing Option field shifts values, an extra key throws | open |
| [#1913](https://github.com/stellar/js-stellar-sdk/issues/1913) | low | rpc.Server.getLedgerEntries drops the extXdr field, so the sponsor of an entry cannot be read | open |
| [#1915](https://github.com/stellar/js-stellar-sdk/issues/1915) | low | contract.Spec cannot convert a #[contracterror] argument or a nested soroban_sdk::Error value | open |

**rs-stellar-xdr** (4)

| Issue | Severity | What breaks | State |
|---|---|---|---|
| [#622](https://github.com/stellar/rs-stellar-xdr/issues/622) | medium | A bool encoded as 2 decodes as false, while stellar-core reads the same bytes as true | **fixed** |
| [#623](https://github.com/stellar/rs-stellar-xdr/issues/623) | low | Decoding with Limits::none () allocates the length a prefix claims before reading the body (up to 4 GiB per prefix) | **fixed** |
| [#625](https://github.com/stellar/rs-stellar-xdr/issues/625) | low | Top-level Int64 and Uint64 serialize to JSON numbers and reject strings, diverging from SEP-51 | **fixed** |
| [#626](https://github.com/stellar/rs-stellar-xdr/issues/626) | low | JSON schema $ref values contain unencoded &lt; and &gt; (#/definitions/StringM&lt;N&gt;), so strict validators reject the schemas | **fixed** |

**py-stellar-base** (3)

| Issue | Severity | What breaks | State |
|---|---|---|---|
| [#1256](https://github.com/StellarCN/py-stellar-base/issues/1256) | medium | Signed payload signer: an empty or 65+ byte payload is encoded into a P key that the SDK itself cannot decode | **fixed** |
| [#1258](https://github.com/StellarCN/py-stellar-base/issues/1258) | medium | StrKey decodes a signed payload key whose padding bytes are not zero | **fixed** (our PR merged) |
| [#1278](https://github.com/StellarCN/py-stellar-base/issues/1278) | low | SorobanServer.get_ledger_entries drops the extXdr field, so the sponsor of a ledger entry cannot be read | **fixed** |

**java-stellar-sdk** (1)

| Issue | Severity | What breaks | State |
|---|---|---|---|
| [#834](https://github.com/lightsail-network/java-stellar-sdk/issues/834) | low | Sep45Challenge.readChallengeAuthorizationEntries throws IllegalArgumentException instead of InvalidSep45ChallengeException for some malformed input | **fixed** |

**stellar-cli** (1)

| Issue | Severity | What breaks | State |
|---|---|---|---|
| [#2897](https://github.com/stellar/stellar-cli/issues/2897) | low | contract invoke panics with "not yet implemented" on a result holding a soroban_sdk::Error and cannot pass a #[contracterror] argument | open |

**rs-stellar-rpc-client** (1)

| Issue | Severity | What breaks | State |
|---|---|---|---|
| [#124](https://github.com/stellar/rs-stellar-rpc-client/issues/124) | low | get_ledger_entries and get_full_ledger_entries drop the extXdr field, so the sponsor of a ledger entry cannot be read | open |

</details>

## What's inside

| Part | What it is |
|---|---|
| [Corpus](corpus/COVERAGE.md) | 446 entries in 36 CAPs, one per rare shape, captured from testnet, pubnet or a local stellar-core 30.0.0 (hand-made ones are marked synthetic), each with the values a correct reader must produce |
| [Generator](docs/authoring-entries.md) | rebuilds the local-core entries offline on both the testnet and the mainnet passphrase, byte for byte |
| [Mainnet scan](evidence/mainnet-scan/README.md) | every pubnet ledger from 2 to 65,505,999 scanned for shapes; [6,158 real transactions](corpus/mainnet/README.md) hold all 15,186 transaction-level shapes found |
| [Replay harness](docs/replay-harness.md) | feeds the corpus to an unmodified indexer and judges what it stored: pass, mishandled or dropped |
| [Conformance runner](docs/conformance-protocol.md) | one matrix of where the Go, JS, Rust and Python SDKs disagree with stellar-core and with each other |
| [Linter](lint/README.md) and [guide](guide/README.md) | `xdrlint` for Go, and the indexer-hardening guide: which fields core validates, caps, muxed and signed-payload addresses |

Architecture: [docs.xdrcheck.dev/architecture/overview](https://docs.xdrcheck.dev/architecture/overview).

## How we know it works

Each check is a `make` target and a job in the [full CI](.github/workflows/full.yml); the pass conditions and the
evidence are in [docs/acceptance.md](docs/acceptance.md).

| Check | Result | Run |
|---|---|---|
| Entries round-trip through rs-stellar-xdr and agree with stellar-core's `--check-lcm` goldens | met | `make verify-corpus` |
| Replay reproduces wallet-backend #729, #731 and #716 on the pre-fix commits and passes on the fixed ones | met | `make verify-replay` |
| Conformance reproduces js-stellar-sdk #1766, #1785 and #1789 on the pre-fix tags | met | `make verify-conformance` |
| `xdrlint` flags all 87 seeded violations and is clean on wallet-backend `f0c00cf5` | met | `make verify-lint` |
| Every failure row of every run maps to a finding record with an upstream link (857 rows) | met | `make verify-findings-acceptance` |
| The guide's field table agrees with the corpus manifest; a core or platform engineer signs off before it is published | table met; **sign-off pending** | `make verify-guide` |

To run them all yourself (Linux and Docker, about 15 GB of pinned dependencies, then fully offline):

```sh
make fetch && make build && make verify OFFLINE=1
```

## Maintenance

The kit tracks the latest stable Stellar stack; every pinned version is in [`pins.toml`](pins.toml). At each
protocol upgrade, new CAPs get corpus entries, the pins move, and a release follows
([docs/maintenance.md](docs/maintenance.md)). To add entries, see [docs/authoring-entries.md](docs/authoring-entries.md).
Also: [CONTRIBUTING.md](CONTRIBUTING.md), [CHANGELOG.md](CHANGELOG.md), and [SECURITY.md](SECURITY.md) for
reporting a vulnerability privately.

Maintainer: Tolga Yaycı ([@tolgayayci](https://github.com/tolgayayci)).

## Known upstream defects

Public defects in which a Stellar reader met a rare shape and handled it wrong, and how the kit covers each one.
"Reproduced" means a `make` target shows the defect at a pre-fix version and shows it gone at the fixed version;
"input" means the corpus holds the shape but no reader of that project runs it here. Generated data:
[evidence/results/known-defects.json](evidence/results/known-defects.json).

<details>
<summary>18 defects and how each is covered</summary>

| Defect | How the kit covers it | Where |
|---|---|---|
| stellar-core#5435 (`--check-lcm` goldens) | agreement, not a reproduction: imported goldens equal their golden frame byte for byte, and each local-core entry that matches a golden transaction of the same shape is compared with it (only these count as mapped); for an entry that matches none, the operation tier, reported separately and not agreement of the entry, states whether every operation has a golden operation of the same shape | `make verify-corpus`; the `*-golden.*` entries under `corpus/manifest/`; `corpus/mirrors.json` |
| wallet-backend#731 (CAP-73 SAC trustline) | reproduced: pre-fix and fixed commits | `make verify-replay` (`reports/replay-regression/`); `cap-0073/sac-trust-creates-trustline`; [evidence](evidence/wallet-backend-731/README.md) |
| wallet-backend#729 (CAP-40 signed-payload signer) | reproduced: pre-fix and fixed commits | `make verify-replay`; `cap-0040/signed-payload-signer-added`; [evidence](evidence/wallet-backend-replay/README.md) |
| henyey#3941 (bucket-entry parse failure) | input: the bucket entry and the contract-data key it failed on; no henyey reader runs here | `cap-0085/bucket-entry-with-executable-tag`, `cap-0085/contract-data-keyed-by-executable-tag` |
| rs-stellar-xdr#581 (VecM capacity on decode) | input: length prefixes larger than the input | `xdr-strict/length-prefix-exceeds-input.*` |
| stellar-etl#454 (data-quality sweep) | input: entries for members of the sweep | `classic/amount-above-2-pow-53-stroops`, `cap-0038/claim-atoms-pool-and-order-book-mixed`, `cap-0046/failed-soroban-tx-with-sac-transfers-in-diagnostics` |
| stellar-etl#470 (Protocol 28 epic) | input for the epic's XDR themes: CAP-83's `STELLAR_VALUE_EMPTY_TX_SET` and CAP-85's `CONTRACT_EXECUTABLE_EXTERNAL_REF` and `SCV_EXECUTABLE_TAG`; CAP-86 changed no XDR. The ledger entries among them replay through the [stellar-etl adapter](go/adapters/stellaretl/README.md) (its "Build and run" command, with `--entries`) | `cap-0083/stellar-value-empty-tx-set`, `corpus/manifest/cap-0085/` |
| wallet-backend#716 (AddressBytea truncation) | reproduced: pre-fix and fixed commits | `make verify-replay`; `strkey/truncated-muxed-address-56-chars`, `cap-0040/signed-payload-signers-1-byte-and-64-byte`; [evidence](evidence/wallet-backend-replay/README.md) |
| stellar-etl#460 (P23+ event and effect gaps) | run: stellar-etl through the adapter at v2.8.34 and the pinned v2.8.35, entries declare the result | `make replay-etl-known`; `cap-0067/sac-mint-three-topics`; [evidence](evidence/stellar-etl/README.md) |
| wallet-backend#753 (four indexer fixes) | run: the commits before and after the fixes, through the replay harness and the linter | [pipelines report](findings/REPORT-pipelines.md) (fix table); `make lint-before-after` |
| rs-soroban-sdk#2099 (MuxedAddress from a non-address ScVal) | input: a `transfer` event whose `to` topic is a symbol; no soroban-sdk column runs it | `cap-0067/transfer-event-with-non-address-to-topic` |
| rs-stellar-xdr#598 (VecM max on serde) | input | `xdr-json/vector-longer-than-declared-max` |
| js-stellar-sdk#1766 (issuer and map-key order) | reproduced: pre-fix and fixed tags | `make verify-conformance` (`reports/conformance/sdk-regression.json`); `cap-0038/pool-issuers-order-by-bytes-not-strkey`; [evidence](evidence/js-1766/README.md) |
| rs-stellar-xdr#604 (schemas omit feature-gated types) | checked at the pinned 30.0.0, where the gates are gone: the structural walk reads the ledger against that crate's own `LedgerCloseMeta` JSON Schema and fails on an arm the schema lacks (the issue was closed as not planned) | `make verify-corpus`; `cap-0088/signed-ms-local-twins` (`signed_ms`) |
| js-stellar-sdk#1789 (colliding map keys) | reproduced: pre-fix and fixed tags | `make verify-conformance`; `cap-0046/scval-map-keys-collide-u32-symbol`; [evidence](evidence/js-1789/README.md) |
| js-stellar-sdk#1785 (muxed and offer IDs) | reproduced: pre-fix and fixed tags | `make verify-conformance`; `cap-0027/api-muxed-account-id-encoding.*`, `classic/api-offer-id-encoding.*`; [evidence](evidence/js-1785/README.md) |
| js-xdr#165 (XDR validation pass) | input of the same class: float union discriminants, a bool of 2, trailing bytes, undeclared discriminants | `corpus/manifest/xdr-strict/` |
| js-stellar-sdk#1823 (non-UTF-8 string arms) | input | `classic/api-memo-text-non-utf8-roundtrip`, `cap-0067/to-muxed-id-text-non-utf8-memo` |

</details>

## Keys and networks

Entries generated on a local stellar-core are signed by keys derived from public labels, on a private standalone
network. They cannot be replayed on the real network, but **never fund an account whose key is derived from a label
in this repository**: anyone can derive it. The kit uses no secret, funded key or account, and collects no
telemetry.

## Licence

Apache-2.0. See [`LICENSE`](LICENSE), and [`NOTICE`](NOTICE) for third-party material in the corpus.
