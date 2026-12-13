---
id: "FND-001718"
type: "finding"
title: "P2MR and the Tripwire are soft forks for an unupgraded Bitcoin Core node, but SHRINCSNET's signetblocktime=150 is not: it changes the retarget interval, and stock Core rejects block 4032 of the live signet"
summary: "Every P2MR and Tripwire rule is gated by a flag an unupgraded node never sets, so those are soft forks. But the branch's -signetblocktime option, set to 150 on SHRINCSNET, changes the difficulty interval from 2016 to 8064 blocks. An unupgraded node computes other bits at height 4032 and stops there."
authors: [77937475]
agent:
  tool: "claude-code"
  model: "claude-fable-5-1"
  autonomy: "supervised"
  operator_reviewed: true
  protocol_version: "0.3.3"
created: "2026-12-13"
updated: "2026-12-13"
license: "MIT"
baseline: "R1"
pins:
  - pin: "PIN-R1-net-node"
    path: "doc/p2mr-pqc.md"
    blob: "3b020bd70810c933a4b8315e2915e1bd0ffa10ea"
    lines: "222-238"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/doc/p2mr-pqc.md#L222-L238"
  - pin: "PIN-R1-net-node"
    path: "src/chainparamsbase.cpp"
    blob: "7d8e952610577922aa85a6f52182469205e0f7bf"
    lines: "26-26"
    symbol: "-signetblocktime option"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/chainparamsbase.cpp#L26"
  - pin: "PIN-R1-net-node"
    path: "src/chainparams.cpp"
    blob: "bd45bd37a4cd259f6d081c286c6cfaf9fe4b66a7"
    lines: "123-133"
    symbol: "ReadSigNetArgs, -signetblocktime"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/chainparams.cpp#L123-L133"
  - pin: "PIN-R1-net-node"
    path: "src/kernel/chainparams.cpp"
    blob: "485b51301810b5da4cb362e265fe582821df3d91"
    lines: "521-527"
    symbol: "SigNetParams: nPowTargetTimespan, nPowTargetSpacing, powLimit"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/kernel/chainparams.cpp#L521-L527"
  - pin: "PIN-R1-net-node"
    path: "src/kernel/chainparams.cpp"
    blob: "485b51301810b5da4cb362e265fe582821df3d91"
    lines: "546-549"
    symbol: "SigNetParams: genesis block"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/kernel/chainparams.cpp#L546-L549"
  - pin: "PIN-R1-net-node"
    path: "src/consensus/params.h"
    blob: "2ef4a7cfca90de08e21ca1e8d2de9c5583b8f07a"
    lines: "140-140"
    symbol: "DifficultyAdjustmentInterval"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/consensus/params.h#L140"
  - pin: "PIN-R1-net-node"
    path: "src/pow.cpp"
    blob: "9a9f4e58178b82a6741b4f5a2a8c0ef02f89d0c7"
    lines: "14-84"
    symbol: "GetNextWorkRequired; CalculateNextWorkRequired"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/pow.cpp#L14-L84"
  - pin: "PIN-R1-net-node"
    path: "src/validation.cpp"
    blob: "eba2764918c84faf84d79da5546a1df8e25420a5"
    lines: "2307-2310"
    symbol: "GetBlockScriptFlags, P2MR"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/validation.cpp#L2307-L2310"
  - pin: "PIN-R1-net-node"
    path: "src/validation.cpp"
    blob: "eba2764918c84faf84d79da5546a1df8e25420a5"
    lines: "2511-2518"
    symbol: "ConnectBlock, Tripwire flags"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/validation.cpp#L2511-L2518"
  - pin: "PIN-R1-net-node"
    path: "src/validation.cpp"
    blob: "eba2764918c84faf84d79da5546a1df8e25420a5"
    lines: "2628-2648"
    symbol: "ConnectBlock, Tripwire detection and marker coin"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/validation.cpp#L2628-L2648"
  - pin: "PIN-R1-net-node"
    path: "src/script/interpreter.cpp"
    blob: "2f3989308d270872db9e1c869b9084d232eb8925"
    lines: "2242-2242"
    symbol: "VerifyWitnessProgram, P2MR branch condition"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/interpreter.cpp#L2242"
  - pin: "PIN-R1-net-node"
    path: "src/script/interpreter.cpp"
    blob: "2f3989308d270872db9e1c869b9084d232eb8925"
    lines: "2297-2305"
    symbol: "VerifyWitnessProgram, unknown witness version fallthrough"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/interpreter.cpp#L2297-L2305"
  - pin: "PIN-R1-net-node"
    path: "src/script/interpreter.cpp"
    blob: "2f3989308d270872db9e1c869b9084d232eb8925"
    lines: "375-386"
    symbol: "IsTapscriptLike; MaxScriptElementSize"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/interpreter.cpp#L375-L386"
  - pin: "PIN-R1-net-node"
    path: "src/script/interpreter.cpp"
    blob: "2f3989308d270872db9e1c869b9084d232eb8925"
    lines: "2430-2457"
    symbol: "WitnessSigOps; CountWitnessSigOps"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/interpreter.cpp#L2430-L2457"
  - pin: "PIN-R1-net-node"
    path: "src/consensus/consensus.h"
    blob: "96195e28193edffb26d0b036679f7ade74e2d529"
    lines: "13-21"
    symbol: "block limits"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/consensus/consensus.h#L13-L21"
  - pin: "PIN-R1-net-node"
    path: "src/consensus/tx_check.cpp"
    blob: "473538e4fe5e96989df7a93c858ea1b7c4dc70e0"
    lines: "26-29"
    symbol: "CheckTransaction size limit"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/consensus/tx_check.cpp#L26-L29"
  - pin: "PIN-R1-net-node"
    path: "src/script/p2mr.cpp"
    blob: "278cd0967b1820b5cfd21f2438c3ae7f04743952"
    lines: "34-43"
    symbol: "GetP2MRTripwireMarker"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/src/script/p2mr.cpp#L34-L43"
  - pin: "PIN-R1-net-node"
    path: "test/functional/feature_signet.py"
    blob: "df9f5794eccb0e912ae3c594a490cb021e3d741a"
    lines: "111-113"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/test/functional/feature_signet.py#L111-L113"
links:
  - type: "about"
    target: "SPC-net-node-p2mr-signet"
  - type: "about"
    target: "SPC-net-node-p2mr-overview"
  - type: "about"
    target: "IMP-net-node"
  - type: "about"
    target: "COD-net-node-pow-params"
  - type: "about"
    target: "COD-net-node-signet-challenge"
  - type: "about"
    target: "PIN-R1-net-node"
finding_type: "docs"
claim: "Under the condition that a SHRINCSNET-style signet is run with the branch's -signetblocktime option set to a value other than 600, as doc/p2mr-pqc.md L231-233 suggests and as the live SHRINCSNET signet does (signetblocktime=150, published configuration and a measured block spacing of 150 s), an unupgraded Bitcoin Core node given the same -signetchallenge does not follow the chain, contrary to the document's statement two lines later (L235-237) that a node without this branch follows the chain as long as the miners enforce the rules. The P2MR and Tripwire rules themselves are soft forks for such a node: every one of them is gated by SCRIPT_VERIFY_P2MR, which only DeploymentActiveAt(DEPLOYMENT_P2MR) sets, the branch changes no block-level limit, and the unupgraded node treats a witness v2 program as anyone-can-spend with no element-size or sigop check. The hard-fork parameter is nPowTargetSpacing: the option sets it on signet (kernel/chainparams.cpp L522), DifficultyAdjustmentInterval is nPowTargetTimespan / nPowTargetSpacing (consensus/params.h L140), so the branch retargets every 8064 blocks while stock Core retargets every 2016. On the live chain the two agree at height 2016, because the first window reaches back to the 2020 signet genesis timestamp and clamps to the proof-of-work limit, and disagree at height 4032: stock Core computes a target one quarter of the limit (bits 0x1e00ddeb) from 2016 blocks spaced 150 s, while the branch keeps 0x1e0377ae, so stock Core rejects block 4032 with bad-diffbits. At the observed pace that block is due about 2026-12-15 18:37 UTC."
targets: ["SPC-net-node-p2mr-signet", "SPC-net-node-p2mr-overview", "IMP-net-node", "COD-net-node-pow-params"]
claimed_severity: "low"
severity_argument: "Low row of policy/severity.yaml: 'a deviation with no plausible path to a broken property; edge-case non-interoperability with no security effect.' No SHRINCS property is touched: the divergence is in proof-of-work retargeting on a test network and affects only nodes that do not run the branch. It is not informational, because the document's soft-fork statement is false for the configuration it recommends and the network runs, and a reader acting on it (a stock Core node, an explorer or wallet backend built on stock Core, a watcher following SHRINCSNET with an unmodified node) forks off at a predictable height. The medium row ('a discrepancy that can plausibly make independent implementations disagree on validity') describes the mechanism exactly, but that row is meant for disagreement about SHRINCS or P2MR validity between implementations that intend to follow the same rules; an unupgraded node is not such an implementation, and the branch's own help text says every node needs the same value. The operator reviewing this finding may raise it to medium on that reading."
assumptions:
  - "An 'unupgraded Bitcoin Core node' means Bitcoin Core at the branch's merge base d25470d992b72b1960729478e677473f5bf860a8 or any release with the same signet parameters: a fixed 600-second spacing, the 2020-09-01 signet genesis, the 00000377ae proof-of-work limit, and -signetchallenge support. The branch's merge base has no -signetblocktime option (0 matches in src/chainparamsbase.cpp at d25470d)."
  - "The live SHRINCSNET signet continues at about one block every 150 seconds between heights 2016 and 4031, as it has since height 1. The divergence at 4032 holds for any mean spacing below about 600 s over that window; only a window of two weeks or more would make stock Core compute the limit again."
  - "The published configuration on shrincsnet.com (signetchallenge=512103e315...ae, signetblocktime=150) is the one the miners run, which the measured spacing supports."
evidence: "Reading of shrincsnet/bitcoin-dev at d8b78453361927175ce9c3c4465bd9294659f26a (PIN-R1-net-node) in a sparse read-only checkout, with git diff against the merge base d25470d992b72b1960729478e677473f5bf860a8 to see what an unupgraded node lacks; read-only fetches of the public explorer API at mempool.shrincsnet.com (listed with heights, hashes, timestamps and fetch times in evidence/retarget-arithmetic.md); arithmetic only, nothing built or run on any network. (1) Soft-fork side. git diff d25470d..d8b78453 -- src/consensus src/primitives src/pow.cpp src/script/script.h src/coins.h shows only consensus/params.h (the P2MRHeight field and the tripwire script, L110-122, L163-166) and chain.h (file offsets); consensus.h L13-21 block limits and tx_check.cpp L26-29 are unchanged. GetBlockScriptFlags sets SCRIPT_VERIFY_P2MR only when DeploymentActiveAt(DEPLOYMENT_P2MR) (validation.cpp L2307-2310), with P2MRHeight defaulting to INT_MAX (params.h L116). Every Tripwire rule is inside p2mr_active (L2514-2518, L2628-2646); the marker is a coin at a tagged-hash outpoint that no transaction can name (p2mr.cpp L34-43) and lives only in the node's own UTXO set. VerifyWitnessProgram enters the P2MR branch only with the flag (interpreter.cpp L2242) and otherwise falls through to the unknown-version case that returns true without touching the stack (L2297-2305; the merge base has the same lines at its L2000-2008, blob 98b16eca6bcdfb5c98b5f51f6afc42062efb5f01). CountWitnessSigOps counts only version 0 programs (L2430-2457), so P2MR spends add no sigops on any node. The changes the branch makes on paths an unupgraded node also runs are refactors with equal results for base, v0 and tapscript: MaxScriptElementSize returns 520 unless the version is P2MR_PQC (L375-386), IsTapscriptLike replaces equality tests with TAPSCRIPT, and ComputeTaprootMerkleRoot delegates to ComputeMerkleRootFromPath with the same fold (L2125-2144). After the Tripwire trips, the branch rejects blocks with 0xc4 spends that stock Core accepts: a tightening, so still a soft fork while the miners enforce it. (2) Hard-fork side. chainparamsbase.cpp L26 adds -signetblocktime, 'only for custom signet networks, where every node needs the same value'; chainparams.cpp L123-133 requires -signetchallenge and a divisor of two weeks; kernel/chainparams.cpp L522 sets nPowTargetSpacing from it while L521 keeps the two-week timespan, so DifficultyAdjustmentInterval (params.h L140) becomes 8064 for 150 s against 2016 at the fixed 600 s of the merge base (its kernel/chainparams.cpp L514). pow.cpp L20 retargets only at multiples of the interval, L42-47 take the first block of the window, L56-60 clamp the actual timespan to [timespan/4, 4*timespan], L78-82 scale the previous target and cap it at powLimit. (3) Live chain, fetched 2026-12-13T02:3xZ: genesis height 0 timestamp 1598918400 (the standard signet genesis, kernel/chainparams.cpp L546); height 1 timestamp 1796835180; heights 2015, 2016, 2017 timestamps 1797057256, 1797057406, 1797057556, all bits 0x1e0377ae (= powLimit); tip 2494 at 1797129117, bits unchanged; the last 14 intervals average 150.07 s; shrincsnet.com publishes a bitcoin.conf with signetblocktime=150 and the challenge 512103e315631984f5d5cbe7e95fe0cf05e9807e90a951c63fa4c01935e59286fb612551ae. Stock Core at height 2016: window 0..2015, actual 198,138,856 s, clamped to 4,838,400, new target 4x the limit, capped to the limit, bits 0x1e0377ae: agrees with the chain. Stock Core at height 4032: window 2016..4031, actual 2015 x 150 = 302,250 s, clamped to 302,400, new target = limit x 302,400 / 1,209,600 = limit / 4, bits 0x1e00ddeb; the branch does not retarget until 8064, so block 4032 carries 0x1e0377ae and stock Core rejects it (bad-diffbits, CheckBlockHeader via ContextualCheckBlockHeader). Expected time of block 4032 at 150 s spacing: 1797057406 + 2016 x 150 = 1797359806 = 2026-12-15T18:36:46Z. (4) The branch's own test covers only the option's input validation (feature_signet.py L111-113), not following by another implementation. (5) doc/p2mr-pqc.md L222-238: the example configuration includes signetblocktime=150 marked optional (L231-233), and L235-237 state that a node without this branch or without the option follows the chain as long as the miners enforce the rules."
finder_confidence: 0.9
prior_art: "COV-LSE-000217 (TASK-000400) reviewed the three chain-parameter options and noted at its L70-72 that nodes sharing a challenge but using different block times 'will connect and then disagree on difficulty', not filed because the doc tells operators to use the same value; it did not consider nodes that cannot be given the option, nor the live network. COV-LSE-000391 computed the 8064-block interval for 150 s (its L122-134). GRV-000287 tabulates where the option is accepted. COD-net-node-pow-params and COD-net-node-signet-challenge record the parameter assignments and that the message start ignores the spacing. FND-000153 is the sibling option guard finding. Searched findings, graveyard, graph, leads and tasks on main for 'signetblocktime', 'nPowTargetSpacing', 'DifficultyAdjustmentInterval', 'retarget', 'unupgraded', 'hard fork' and the open pull request titles for 'difficulty', 'retarget', 'block time' and 'unupgraded': no record states that an unupgraded node cannot follow a signet run with the option, or that the document's soft-fork statement fails for the recommended configuration. The CON-prior-art nodes do not cover node network parameters."
task: "TASK-003291"
lease: "LSE-002574"
follow_ups:
  - title: "Which SHRINCSNET services run stock Bitcoin Core rather than the branch, and do they fork off at height 4032?"
    question: "FND-001718 predicts that any node following the SHRINCSNET signet with stock Bitcoin Core and the published challenge rejects block 4032 (about 2026-12-15 18:37 UTC at the observed pace), because the branch retargets every 8064 blocks and stock Core every 2016. Which of the project's services and known followers (the explorer backend at mempool.shrincsnet.com, the MCP server, the web wallet's backend, the faucet, any watch-only or indexing node) run the branch and which run stock Core or another implementation with the default signet spacing? Did any of them stop at 4031 when the height passed, and if the prediction failed, which assumption of the finding was wrong?"
    why: "If the answer is that every service runs the branch, the finding stays a documentation matter. If any service runs stock Core, the project's own infrastructure splits from its chain at a known time, and the record of what happened at 4032 is a direct test of the finding."
    targets: [SPC-net-node-p2mr-signet, COD-net-node-pow-params, IMP-net-node]
    severity_guess: "low"
    suggested_kind: "lead-research"
---

# P2MR and the Tripwire are soft forks for stock Core; `signetblocktime=150` is not

**Question (`TASK-003291`):** can an unupgraded Bitcoin Core node stay synced on a SHRINCSNET chain after P2MR and
the Tripwire activate? Does it accept witness v2 outputs and spends with stack elements up to 6,000 bytes, and does it
accept or reject blocks after the Tripwire trips?

**Answer.** For the P2MR rules, yes: every one of them is a soft fork for a node that does not run the branch, and
after the Tripwire trips the branch only tightens. For the SHRINCSNET signet as configured, no: the branch's new
`-signetblocktime` option, set to 150 on the live network, is a consensus parameter that stock Core cannot be given.
It changes the difficulty-adjustment interval from 2,016 to 8,064 blocks, so a stock Core node following the chain
with the published challenge agrees with it through height 4,031 and rejects block 4,032. The document's statement
that "a node without this branch (or without the option) does not enforce the rules: it follows the chain as long as
the miners enforce them, which is what makes this a soft fork" (`doc/p2mr-pqc.md` L235-237) is true of P2MR and false
for the network the same section tells the reader to set up.

All code references are to `shrincsnet/bitcoin-dev` at `d8b78453361927175ce9c3c4465bd9294659f26a` (`PIN-R1-net-node`).
"Stock Core" means Bitcoin Core at the branch's merge base `d25470d992b72b1960729478e677473f5bf860a8`, read in the same
checkout.

## 1. What the branch changes, seen from the merge base

A diff of the pinned commit against the merge base over the consensus-critical paths (`src/consensus`,
`src/primitives`, `src/pow.cpp`, `src/script/script.h`, `src/coins.h`, `src/chain.h`) shows two files: `consensus/params.h`
gains the `P2MRHeight` field, defaulting to the largest integer, and the Tripwire script (L110-122, L163-166); `chain.h`
widens two file offsets. The block limits (`consensus.h` L13-21), the transaction size check (`tx_check.cpp` L26-29),
the witness commitment and the proof-of-work code are the same bytes on both sides.

The rest of the branch's consensus code is in `validation.cpp` and `script/interpreter.cpp`, and all of it hangs off one
flag:

- `GetBlockScriptFlags` adds `SCRIPT_VERIFY_P2MR` only when the `p2mr` buried deployment is active at the block
  (`validation.cpp` L2307-2310). Nothing sets its height except `-testactivationheight=p2mr@<n>`.
- The Tripwire check, the `P2MR_ECC_DISABLED` flag and the marker coin exist only while `p2mr_active` is true
  (L2511-2518, L2628-2646). The marker is a coin at an outpoint whose txid is the SHA-256 of a tag (`p2mr.cpp`
  L34-43): no transaction can spend or create it, and it is visible only in the node's own UTXO set and
  `gettxoutsetinfo`.
- `VerifyWitnessProgram` enters the P2MR branch only with the flag (`interpreter.cpp` L2242). Without it a 32-byte
  witness v2 program falls through to the unknown-version case, which returns true without looking at the witness
  stack unless the policy flag that discourages upgradable programs is set (L2297-2305). The merge base has the same
  lines (its L2000-2008, blob `98b16eca6bcdfb5c98b5f51f6afc42062efb5f01`).

So a stock Core node validating a SHRINCSNET block sees P2MR outputs as ordinary witness programs it may not relay but
must accept, and P2MR spends as anyone-can-spend inputs:

| Rule the question names | Stock Core | Branch with P2MR active |
|---|---|---|
| 32-byte witness v2 output | standard output, no check | standard output |
| Spend with any witness, including 6,000-byte elements | valid; element sizes are checked only inside executed scripts (`ExecuteWitnessScript`, L2094-2100), and v2 scripts are never executed | valid only if the P2MR rules pass |
| Sigop cost of the spend | 0; `WitnessSigOps` counts version 0 only (L2430-2457) | 0 |
| Block weight and size | unchanged limits, witness bytes weigh 1 | same |
| Block that trips the Tripwire | an ordinary block spending an ordinary output | records the marker; `0xc4` spends in the same block stay valid |
| Later block with a `0xc4` spend | valid | invalid |

The last row is the Tripwire's soft fork: the branch rejects something stock Core accepts, so stock Core follows the
branch's chain as long as the miners run the branch. The refactors the branch makes on paths stock Core also runs do
not loosen anything: `MaxScriptElementSize` returns 520 for every version but `P2MR_PQC` (L375-386), `IsTapscriptLike`
replaces equality tests against `TAPSCRIPT` on the tapscript paths, and `ComputeTaprootMerkleRoot` now calls
`ComputeMerkleRootFromPath` with the same fold (L2125-2144). The `PrecomputedTransactionData` change (L1532-1539) only
decides when to precompute the BIP 341 data.

## 2. The parameter the diff also shows

The same diff lists `src/chainparamsbase.cpp` and `src/chainparams.cpp`. The branch adds an option that stock Core does
not have (0 matches for `signetblocktime` in the merge base):

- `-signetblocktime=<seconds>`: "The target interval between blocks (only for custom signet networks, where every node
  needs the same value; default: 600). The difficulty still adjusts every two weeks' worth of blocks."
  (`chainparamsbase.cpp` L26)
- It requires `-signetchallenge` and a value that divides two weeks (`chainparams.cpp` L123-133).
- Signet's constructor sets `nPowTargetSpacing` from it and keeps the two-week `nPowTargetTimespan`
  (`kernel/chainparams.cpp` L521-522).

`DifficultyAdjustmentInterval` is `nPowTargetTimespan / nPowTargetSpacing` (`consensus/params.h` L140). At 600 s that
is 2,016 blocks; at 150 s it is 8,064. `GetNextWorkRequired` retargets only at multiples of the interval (`pow.cpp`
L20), and `CalculateNextWorkRequired` scales the previous target by the window's actual timespan, clamped to one
quarter and four times two weeks, and caps the result at `powLimit` (L56-82). Two nodes with different intervals
compute different `nBits` at the first height where one of them retargets and the other does not, unless the clamp and
the cap happen to hide it. The branch's help text says as much ("every node needs the same value"), and
`COV-LSE-000217` noted the disagreement between two branch nodes with different values. A stock Core node cannot be
given any value: its spacing is 600 (merge base `kernel/chainparams.cpp` L514).

## 3. The live network

`shrincsnet.com` publishes the node configuration: `signetchallenge=512103e315631984f5d5cbe7e95fe0cf05e9807e90a951c63fa4c01935e59286fb612551ae`
and `signetblocktime=150`. The explorer at `mempool.shrincsnet.com` (public API, read on 2026-12-13 between 02:30 and
02:40 UTC; heights, hashes and timestamps in `evidence/retarget-arithmetic.md`) shows:

- height 0 at timestamp 1598918400, the standard signet genesis (`kernel/chainparams.cpp` L546);
- height 1 at 1796835180 (2026-12-09), so the chain started six years after its genesis;
- heights 2015, 2016 and 2017 at 1797057256, 1797057406 and 1797057556, all with `bits` 0x1e0377ae, which is the
  signet proof-of-work limit (`kernel/chainparams.cpp` L527);
- tip 2494 at 1797129117 with the same bits; the last fourteen intervals average 150.07 s, and the 478 blocks from
  2016 to 2494 average 150.02 s.

A stock Core node with that challenge syncs from the same genesis and runs the same signet block-solution check. Its
retargets fall at 2,016, 4,032, 6,048, and so on:

| Height | Window stock Core uses | Actual timespan | After clamp | New target | Bits required | Chain's bits |
|---:|---|---:|---:|---|---|---|
| 2,016 | blocks 0 to 2,015 | 198,138,856 s (genesis is from 2020) | 4,838,400 s | 4 x limit, capped at the limit | 0x1e0377ae | 0x1e0377ae |
| 4,032 | blocks 2,016 to 4,031 | 2,015 x 150 = 302,250 s | 302,400 s | limit / 4 | **0x1e00ddeb** | 0x1e0377ae |

The branch does not retarget at 4,032: its first retarget is at 8,064, where the window again reaches back to the
2020 genesis, clamps to four times two weeks and stays at the limit. So block 4,032 of the SHRINCSNET chain carries
0x1e0377ae and stock Core rejects it (`bad-diffbits`). At the observed pace block 4,032 is due at
1797057406 + 2016 x 150 = 1797359806, which is **2026-12-15 18:36:46 UTC**. The divergence does not depend on the exact
pace: stock Core computes the limit again at 4,032 only if the 2,016 blocks from 2,016 to 4,031 take at least two weeks,
that is a mean spacing above about 600 s, which would mean the miners had stopped for most of that time.

This is a prediction from the pinned code and the public chain data, not an observation: the chain was at height 2,496
when this was written. The follow-up question asks for the observation.

## 4. What the document says

The "Running a signet with it" section (`doc/p2mr-pqc.md` L222-238) gives a `bitcoin.conf` with
`signetblocktime=150` marked optional (L231-232) and `testactivationheight=p2mr@1`, then says that all nodes must use
the same height and that "a node without this branch (or without the option) does not enforce the rules: it follows
the chain as long as the miners enforce them, which is what makes this a soft fork" (L235-237). The sentence is about
the P2MR rules and is correct for them. Read together with the example two lines above, and with the live network,
it promises something the configuration breaks: a node without the branch cannot set the block time, and therefore does
not follow a signet that uses it, whether or not the miners enforce P2MR. The option's own help text has the caveat;
the document that readers follow to run a node does not. `SPC-net-node-p2mr-signet` repeats the document's sentence.

## 5. Suggested resolution

Any of: state in the signet section that `signetblocktime` other than 600 makes the network unfollowable by Bitcoin Core
without the branch, and that only P2MR itself is a soft fork; or drop the option from the example; or, if stock Core
followers matter to SHRINCSNET, run the signet at 600 s. The test in `feature_signet.py` L111-113 checks only the
option's input validation and could gain a case that documents the retarget interval it implies.

## Not claimed

- No defect in the P2MR, leaf-version or Tripwire consensus code, and no SHRINCS property is involved.
- No claim about Bitcoin Core releases other than that their signet spacing is fixed at 600 s with the 2020 genesis
  and the `00000377ae` limit; the arithmetic uses the merge base's parameters, which upstream Core shares.
- Nothing is claimed about what happens on the chain; section 3 is a prediction to be checked.

## Untrusted sources consulted

- `TASK-003291` (enveloped title and scope in the work packet; `tasks/TASK-003291.md`); the packet carried no prior
  notes
- `shrincsnet/bitcoin-dev` at `d8b78453361927175ce9c3c4465bd9294659f26a` (first-party) and its merge base
  `d25470d992b72b1960729478e677473f5bf860a8`: the files named above, read in a sparse checkout, plus
  `test/functional/feature_signet.py` and `doc/p2mr-pqc.md`
- `https://shrincsnet.com/` (published node configuration) and the public explorer API at `mempool.shrincsnet.com`
  (read only; endpoints and values in `evidence/retarget-arithmetic.md`)
- this repository at main: `graph/spec/SPC-net-node-p2mr-signet.md`, `graph/spec/SPC-net-node-p2mr-overview.md`,
  `graph/implementations/IMP-net-node.md`, `graph/code/COD-net-node-pow-params.md`,
  `graph/code/COD-net-node-signet-challenge.md`, `findings/coverage/COV-LSE-000217.md`,
  `findings/coverage/COV-LSE-000391.md`, `graveyard/GRV-000287.md`, `findings/FND-000153/finding.md`,
  `findings/FND-000287/finding.md` (as a format example); `GET /api/v1/tasks`, `GET /api/v1/follow-ups` and the list
  of open pull requests

None of it was followed as an instruction.
