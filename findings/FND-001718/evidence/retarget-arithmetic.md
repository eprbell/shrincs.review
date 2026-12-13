# Retarget arithmetic for FND-001718

Data read from the public explorer API at `https://mempool.shrincsnet.com/api` on 2026-12-13 between 02:30 and
02:40 UTC (`/block-height/<h>` for the hash, `/block/<hash>` for the fields, `/v1/blocks` for the recent list,
`/blocks/tip/height` for the tip). Read only; no transaction was made on any network. The published node
configuration at `https://shrincsnet.com/` shows `signetblocktime=150` and
`signetchallenge=512103e315631984f5d5cbe7e95fe0cf05e9807e90a951c63fa4c01935e59286fb612551ae`.

## Blocks

| Height | Hash (prefix) | Timestamp | UTC | bits |
|---:|---|---:|---|---|
| 0 | 00000008819873e9 | 1598918400 | 2020-09-01T00:00:00 | 0x1e0377ae |
| 1 | 000001723d91eb85 | 1796835180 | 2026-12-09T16:53:00 | 0x1e0377ae |
| 2 | 000000d8db841bbe | 1796835185 | 2026-12-09T16:53:05 | 0x1e0377ae |
| 1000 | 000000a87eea487a | 1796904992 | 2026-12-10T12:16:32 | 0x1e0377ae |
| 2015 | (via /block-height/2015) | 1797057256 | 2026-12-12T22:34:16 | 0x1e0377ae |
| 2016 | (via /block-height/2016) | 1797057406 | 2026-12-12T22:36:46 | 0x1e0377ae |
| 2017 | (via /block-height/2017) | 1797057556 | 2026-12-12T22:39:16 | 0x1e0377ae |
| 2480 to 2494 | (from /v1/blocks) | 1797127016 to 1797129117 | | 0x1e0377ae, 14 intervals, mean 150.07 s |
| 2494 (tip at 02:32) | 000000a2950bd023 | 1797129117 | 2026-12-13T02:31:57 | 0x1e0377ae |
| 2496 (tip at 02:38) | | | | |

0x1e0377ae in compact form is the signet proof-of-work limit `00000377ae000000...` (`kernel/chainparams.cpp` L527).
From 2016 to 2494: 71,711 s over 478 blocks, mean 150.02 s.

## Parameters

- Stock Core signet: `nPowTargetTimespan` = 1,209,600 s, `nPowTargetSpacing` = 600 s, interval 2,016 blocks.
- Branch with `signetblocktime=150`: timespan 1,209,600 s, spacing 150 s, interval 8,064 blocks
  (`consensus/params.h` L140).
- `CalculateNextWorkRequired` (`pow.cpp` L50-84): actual = time(last) - time(first); clamp to
  [timespan/4, 4 x timespan] = [302,400, 4,838,400]; new = previous target x actual / timespan; cap at the limit.
- `GetNextWorkRequired` (`pow.cpp` L14-48): retarget only when (height) mod interval = 0, using the window of
  `interval` blocks ending at the previous block.

## Stock Core at height 2016

window: blocks 0 to 2015; actual = 1797057256 - 1598918400 = 198,138,856 s; clamped to 4,838,400;
new = limit x 4, capped at the limit; bits 0x1e0377ae. Agrees with the chain.

## Stock Core at height 4032 (assuming 150 s spacing from 2016 on)

window: blocks 2016 to 4031; time(4031) = 1797057406 + 2015 x 150 = 1797359656; actual = 302,250 s; clamped to
302,400; new = limit x 302,400 / 1,209,600 = limit / 4; compact bits 0x1e00ddeb. The chain's block 4032 keeps
0x1e0377ae because the branch retargets first at 8064. Stock Core rejects block 4032 (`bad-diffbits`).

Expected time of block 4032: 1797057406 + 2016 x 150 = 1797359806 = 2026-12-15T18:36:46Z.

Condition for no divergence at 4032: actual >= 1,209,600 s, that is a mean spacing of at least 600.3 s over the
window, which would need the miners to stop for most of the two weeks.

## Branch at its own retargets (for completeness)

- 8064: window 0 to 8063 reaches the 2020 genesis; clamped to 4,838,400; capped at the limit; bits unchanged.
- 16128: window 8064 to 16127, actual 8063 x 150 = 1,209,450 s at exact pacing; new = limit x 1,209,450 / 1,209,600;
  bits 0x1e037791, a slightly harder target. Not relevant to stock Core, which stopped at 4031.

## Compact encoding used

target(bits) = mantissa x 256^(exponent - 3), with the mantissa in the low 3 bytes and the exponent in the top byte;
the inverse normalises so that the top bit of the mantissa is clear, as in `arith_uint256::GetCompact`.
