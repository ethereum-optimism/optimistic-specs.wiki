This is a high-level overview of Cannon, originally written in support of the Cannon introductory article.

For a deeper dive of the nitty gritty of Cannon, see [Cannon Overview](Cannon-Overview)

TODO: properly introduce minigeth and the preimage oracle

---

In our new design (Optimism Bedrock), a L2 validator simply follows the L1 chain, monitoring it for transaction batches and output commitments (which commit to the chain state after a specific block). Both of these things are submitted by the sequencer.

An L2 validator simply re-run the batches locally, and verify that the state they obtain matches the sequencer’s output commitments. If they don’t, they can challenge the results on L1. This is where Cannon enters the scene.

The goal of the whole affair is to prove, on the L1 chain, that the sequencer lied about the results of the block transition. But we can’t rerun the whole block on L1 — that would be too expensive.

Instead we decompose the problem into two steps, by leveraging minigeth:

1. Find a single MIPS instruction such that the challenger and the defender (i.e. the sequencer) agree on the memory (RAM) of the minigeth program before that step, but disagree on the memory after that step.
2. Run that **single** instruction on the L1 chain.

The first step is what we call the *challenge game* (aka *bisection game* or *binary search*), it is interactive, both parties taking turns in order to isolate the first instruction they disagree on. If a party stops replying until the end of the challenge period, the other party wins by default. Both parties always agree on the initial memory, which is a combination of the initial MIPS state (a commitment to which is stored on L1) and some inputs (e.g. L2 block hash, L2 block number).

In order to run the challenge game, both parties need to submit commitments (Merkle roots) of the minigeth MIPS memory to the L1 [Challenge contract](https://github.com/ethereum-optimism/cannon/blob/master/contracts/Challenge.sol). Cannon has [built-in support](https://github.com/ethereum-optimism/cannon/blob/78196f9ce3a7f46cf06ce243f8cd21096db847d9/mipsevm/main.go#L72-L80) for running minigeth as MIPS and spitting out a commitment to the memory at a given step of the execution.

The second step is as easy as running the single instruction through our on-chain [MIPS interpreter](https://github.com/ethereum-optimism/cannon/blob/78196f9ce3a7f46cf06ce243f8cd21096db847d9/contracts/MIPS.sol). The only caveat is that that instruction may need access to some data, to which we only have a commitment. That data is of two kinds:

1. The MIPS memory. Since we have a commitment to it, we can simply provide the required bytes in advance and prove them against the commitment.
2. The EVM state. This is where the preimage oracle comes into play.

Normally geth reads from the EVM state via an on-disk key-value database. The keys are mostly hashes (Merkle tree nodes), but not exlcusively. minigeth replaces the database with the preimage oracle and converts everything to preimage requests. The MIPS interpreter is aware of the preimage oracle, and returns preimages supplied in advance when it is queried.