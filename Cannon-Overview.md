(Work in progress)

# Cannon Overview

## minigeth

Minigeth is stripped down version of geth that removes the database, and adds a
*preimage oracle* instead.

The preimage oracle takes a hash and returns its preimage. This is most notably
used to read account values, storage values, and contract code.

Obviously, preimages are not computable, so minigeth either needs to query
another node for the preimage, or use pre-supplied images (more on this below).

Running minigeth takes us from an *input hash* to an *output hash*.

- The input hash is the hash, for a given block, of the concatenation of:
    1. the transaction root
    2. the coinbase
    3. the uncle root
    4. the gas limit
    5. the timestamp
- The output hash is the hash, for the same block, of the concatenation of:
    1. the state root
    2. the receipts root

Minigeth can be run in two modes: **MIPS** or **prefetch** (aka x64 or PC).

In MIPS mode:

- The input hash is read from the `0x30000000` EVM contract address, where it
  needs to have been put beforehand (e.g. by the `Challenge.sol` contract, or by
  one of the various `RunXXX` methods in `mipsevm` (see later)).
- Account values, storage values and contract code are read using preimage
  oracle.
- The preimage oracle uses pre-supplied preimages. See details in the `mipsevm`
  section below.

In prefetch mode:

- Minigeth connects to another geth node (URL in env variable `NODE`, defaulting to Infura).
- A block number is supplied on the command line.
- The input hash is computed from data fetched from the node, for the supplied
  block number, and stored in `/tmp/cannon/<chainID>_<blockHash>/input`.
- The preimage oracle queries the node for the preimages, and saves the preimage
  in the `/tmp/cannon/<chainID>_<blockHash>/<hash>` file.
    - This will be the source we use for the pre-supplied preimages in MIPS
      mode.
    - The path is configurable, it's also possible not to searate hashes per block.

You can consult [this issue][minigeth-diff] to get a better sense of the diff
between upstream geth and minigeth.

[minigeth-diff]: https://github.com/ethereum-optimism/cannon/issues/44

### minigeth: Gnarly Details

- The preimage oracle queries are split into one of the different `PrefetchXXX`
  call and a `Preimage` call.
    - In MIPS mode, prefetching is a no-op, and `Preimage` reads from a special
      location in the MIPS memory (see details in `mipsevm` section) but caches
      the value in a Go map.
    - In Prefetch mode, the `PrefetchXXX` calls query the node at most once and cache
      in a Go map, and `Preimage` just reads from the map.
    - The reason for the split between `PrefetchXXX` and `Preimage` is that it's
      necessary to know the "type" of preimage (storage slot, account value,
      ...) in order to query the node.

- Within `minigeth/oracle`:
    - `embedded_mips` implements the oracle for MIPS mode.
    - All other files implement the oracle for prefetch mode.

- Prefetch caching: Besides caching the preimages in a Go map during a single minigeth
  prefetch run, the result of node queries are also cached on disk in
  `/tmp/cannon/json_<json_hash>`, where `json_hash` is the hash of the JSON-RPC
  query. This speeds up subsequent runs for the same block.

## mipigo

Go supports compilation to MIPS. However, the generated executable is in [ELF
format][elf].

[elf]: https://en.wikipedia.org/wiki/Executable_and_Linkable_Format

We'd like to get a pure sequence of MIPS instructions instead. For this purpose,
there is a simple startup routine located in `mipigo/startup/startup.s` (the
binary version is `mipigo/startup/startup.bin`).

The file `mipigo/startup/compile.py` create the new binary by doing the following:

- (??) Generally jiggle things around?
- Add the startup routine at the start of the binary.
- Replace Go garbage collector activation by no-op instructions.

TODO: confirm all of the above with George

## mipsevm

Since we don't have a MIPS machine, we can't run minigeth in MIPS mode directly.
Either we can run it using the Unicorn library (which uses the [QEMU] CPU
emulator), or on the Solidity MIPS interpreter (`MIPS.sol`), which itself runs
on the EVM.

[QEMU]: https://www.qemu.org/

The `mipsevm` program responsability is precisely to load and run the MIPS
binary, either via Unicorn on the EVM.

Besides this, `mipsevm` also needs to intercept the `Preimage` calls in order to
return the pre-supplied preimages.

This interception is based on the `Preimage` implementation in
`minigeth/oracle/embedded_mips.go`, which copies the hash at address
`0x30001000`, then calls `os.Getpid()` (syscall `4020`), then reads the preimage
from address `0x31000000` (the first 4 bytes are the size, followed by the
preimage proper).

For this to work, we have to intercept the preimage request — either the system
call or the read at `0x31000000` — and write the (previously supplied) preimage
at this address.

The `mipsevm` program runs in one of three configuration:

- **unicorn**
    - This configuration runs the MIPS directly on Unicorn, not on the EVM.
    - It hooks Unicorn so that upon a the `os.Getpid()`, we read the preimage
      from disk (`/tmp/cannon/<chainID>_<blockHash>/<hash>` — these are generated when running
      minigeth in prefetch mode).
- **chain**
    - This configuration runs the Solidity MIPS interpreter (`MIPS.sol`) on the EVM.
    - `MIPS.sol` reads the preimage from the `MIPSMemory.sol` contract.
    - The preimages must have been supplied to the contract beforehand.
        - There is an example of this in `mipsevm/compare_evm_to_chain_test.go`.
- **evm**
    - This configuration also runs the Solidity MIPS interpreter on the EVM.
    - The memory address in `MIPS.sol` is set to 0 (instead of a deployment of
      `MIPSMemory.sol`), and the (MIPS) memory is read via `SLOAD`.
    - The state DB implementation is modified (in `mipsevm/minievm.go`) so that
      reading the contact state is able to detect the `os.Getpid()` syscall and
      read the preimage from disk (`/tmp/cannon/<hash>` — generated by minigeth
      in prefetch mode).
    - TODO: "doesn't compute the merkle tree"

The *chain* configuration is the one we care about (it's how the single-step
execution will be run). However, it's also pretty slow, it's useful to have the
two other configurations as alternative trade-offs between speed and closeness
to production environment.

--------------------------------------------------------------------------------
TODO

- the `/tmp/cannon/0_blocknum` transition generated by minigeth prefetch
