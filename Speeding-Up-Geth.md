Below are notes that mostly transcribe George Hotz' ideas on how to make Geth 10x faster.

George would actually claim he can make Geth 100x faster, but 10x of that is requiring faster hardware and larger disks to increase the gas limit.

## Blazing Fast Sync

An anecdote from George is that he recently a full archive node sync. It took him ~2 days with Geth, and ~4 days. This is (a) incredibly fast and (b) the opposite of the commonly expected results. He also noted that during the sync, it was often the case that the process was CPU-bound instead of IO-bound (i.e. Geth's main process at 100% CPU utilization).

How did George make the sync so fast? He had a few tricks:

- He increase Geth's (and Erigon's) database cache size to 64GB (up from 16MB).
- LevelDB was writing on a distributed disk made up of multiple NVME SSDs (must be clarified, he did mention 4 1TB NVME drives in RAID in one of our conversations).
- He ran the sync over a GB ethernet connection.
    - However, unclear to me (norswap) if this was a bottleneck at all.

Erigon's degraded performance can be explained by two facts:
- It separate sync in phases: first download all headers, then validate all header, then download all blocks, etc..
    - Unclear to me (norswap) why this speed up the sync, I would expected the disk to be the clear bottleneck. Does improving cache locality & make codepaths "warmer" when running the blocks really make such a difference? I do trust the Erigon team that his does work in general.
- It writes more data to disk (related to Erigon's DB architecture, which as far as my limited understanding go, allows reading key-value pairs without traversing the state Merkle trie.

In general, George's solution to making Geth 10x faster comes down to:
1. Improving the database.
2. Optmizing Geth under the assumption that disk is not the bottleneck, but the CPU usage is.

Let's examine those in turn.

## Improving the Database

The biggest thing in speeding up geth is to speed up the database. 

1. Refactor geth to use a pure hash → preimage interface to the database.
    - It mostly works like this today, but not entirely, which is a limiting factor.
    - Such a refactor will also make it easy to implement beam sync in Geth.
         - This might be George's EthDenver hackaton project.
         - Beam sync allows a geth node to pull trie nodes on-demand from p2p in order to validate new block while sync is ongoing. This also makes it possible to sync "backwards" (from most recent block to oldest) though that is not mandatory.
              - It also enables light clients that don't store the state at all.
              - Beam sync is orthogonal to Snap sync, which allows syncing from a state snapshot.
         - Beam sync has been mostly rejected on L1 because it would cause too much strain on the p2p network.
         - On L2, beam sync would be useful to add additional L2 nodes without imposing the full disk requirements.
              - Having full nodes as beam sync data providers is a way to incentivize having more nodes validating L2.
              - If required, we can require the clients to store/cache the contracts (since they are the largest preimages, and don't take up a majority of the blockspace).
2. Add a peformant and scalable caching layer, or switch to a database that has one built-in.
    - George's improvement in sync speed mostly from increasing the cache size.
    - To avoid latency, it's preferable to have the caching layer in-process.
    - The database could be on its own machine and shared between multiple geth processes (each with their own cache).
    - One of the big advantage of the caching layer is removing the need to wait after enacting a write.
         - Another background thread can be in charge of periodially flushing things to the database.
3. Change the backed to something more performant than LevelDB
    - It would also be good to be able to prune the database "online" (i.e. while the node is running).
         - norswap: I think geth has been building towards something like this, but not sure where it's at, and how compatible it is with a pure hash → preimage interface.

## Optimizing Geth's CPU usage

The EVM implementation in Geth is a fairly naive interpreter. It could be sped considerably by using JIT compilation techniques.

In particular, a minimal but highly impactful change would be to maintain a counter for each contract, and compile it from EVM bytecode to machine code when hitting a certain threshold.

Further (finer-grained) JIT compilation techniques can be applied, but they're significantly more complex and would bring a smaller speedup than compiling contracts.