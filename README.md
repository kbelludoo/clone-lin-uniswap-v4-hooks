# clone-lin-uniswap-v4-hooks

Experimental **LIN** clone of Uniswap v4-core `Hooks` leftover
(uint64-scale 14 permission bits in the hook address).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/libraries/Hooks.sol` sha256 `297d577998cdede64d48b47b12f15e4f442eea032fbb9676bb3c2f89da89b83c` blob `15e5a38cd9803c1213ab5de060c84473049f0116` (MIT)
  - `src/interfaces/IHooks.sol` blob `5a44a9189012f176fb0702619de19336d42042d1` (MIT)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_hooks.lin`](src/lin_uniswap_v4_hooks.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_hooks_c11.c`](test/oracles/uniswap_v4_hooks_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_hooks_kernel.c`](test/oracles/uniswap_v4_hooks_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_hooks/` and `make uniswap-v4-hooks-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint160/address/uint24/IHooks. Not a production Uniswap v4 PoolManager.

Named goldens (uint64-scale leftover of 14 permission bits):

| id | inputs | result |
|---|---|---|
| has_perm(0x2400, beforeInit) | leftover of comment bits | **1** |
| has_perm(0x2400, afterAdd) | leftover of comment bits | **1** |
| has_perm(0x2400, beforeSwap) | leftover of unset flag | **0** |
| is_valid(0, static) | leftover of address(0) | **1** |
| is_valid(0, dynamic) | leftover of address(0) cannot be dynamic | **0** |
| is_valid(8, static) | leftover of BEFORE_SWAP_DELTA without BEFORE_SWAP | **0** |
| is_valid(136, static) | leftover of paired before-swap + delta | **1** |
| validate(0x2400, 8192) | leftover of HookAddressNotValid | **0** |
| I64MIN addr | leftover of uint160 address | **ok=0** |

Hook id and fee are function arguments (Solidity uses IHooks address + uint24 fee).
Distinct from LPFeeLibrary leftover (dynamic-flag + override strip) and ProtocolFeeLibrary leftover.

## Reproduce proofs (in lin-open)

```
make uniswap-v4-hooks-proof
```

## Not claimed

uint160 / address / uint24 / IHooks / Yul call / abi.encodeCall / ParseBytes / CustomRevert.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
LPFeeLibrary leftover (cloned separately). ProtocolFeeLibrary leftover (cloned separately).
