# Solana Overview

## Design
At any given time a system node is designated as
Leader to generate a Proof of History sequence, providing the network global
read consistency and a verifiable passage of time. The Leader sequences user
messages and orders them such that they can be efficiently processed by other
nodes in the system, maximizing throughput. It executes the transactions
on the current state that is stored in RAM and publishes the transactions
and a signature of the final state to the replications nodes called Verifiers.
Verifiers execute the same transactions on their copies of the state, and publish their computed signatures of the state as confirmations. The published confirmations serve as votes for the consensus algorithm.

## Proof of History (PoH)
PoH is used to encode trustless passage of time into
a ledger - an append only data structure. When used alongside a
consensus algorithm such as Proof of Work (PoW) or Proof of Stake
(PoS), PoH can reduce messaging overhead in a Byzantine Fault Tolerant replicated state machine, resulting inn sub-second finality times.

PoH is designed to create a ledger with verifiable passage of time, i.e. 
duration between events and message ordering. It is anticipated that every node 
in the network will be able to rely on the recorded passage of time in the ledger without trust.
sol
PoH allows verifiers of the network to observe what happened in the past with
some degree of certainty of the time of those events. As the PoH generator is
producing a stream of messages, all the verifiers are required to submit their
signatures of the state within 500ms. This number can be reduced further
depending on network conditions. Since each verification is entered into the
stream, everyone in the network can validate that every verifier submitted
their votes within the required timeout without actually observing the voting
directly

The PoH generator still has to do all the work to produce the state
hash.

## Architecture

### Leader
The Leader is an elected Proof of History generator. It consumes arbitrary
user transactions and outputs a Proof of History sequence of all the transactions that guarantees a unique global order in the system. After each batch
of transactions the Leader outputs a signature of the state that is the result
of running the transactions in that order. This signature is signed with the
identity of the Leader.

### State
A naive hash table indexed by the users address. Each cell contains the full
users address and the memory required for this computation. For example
Transaction table contains 32 bytes. Proof of Stake bonds table contains 64 bytes.

### Verifier, State Replication
The Verifier nodes replicate the blockchain state and provide high availability
of the blockchain state. The replication target is selected by the consensus
algorithm, and the validators in the consensus algorithm select and vote the
Proof of Replication nodes they approve of based on off-chain defined criteria.
The network could be configured with a minimum Proof of Stake bond
size, and a requirement for a single replicator identity per bond.

### Validators
These nodes are consuming bandwidth from Verifiers. They are virtual nodes,
and can run on the same machines as the Verifiers or the Leader, or on
separate machines that are specific to the consensus algorithm configured for
this network.

### Synchronization
Solana claims that Proof of Work needs verifiably large block times (~10 minutes) so that
validators do not create valid blocks at the same time.

Proof of Stake systems use wallclock timestamps that are accurate within an hour or two due to clock drift and variance in network latencies. These systems then lengthen block times as well to ensure that median timestamps are increasing.

In Solana, blocks are broken into smaller groups of transactions called entries. Entries are sent to validators before block consensus.

Solana technically never sends a block, but uses the term to describe the sequence of entries that validators vote on to achieve confirmation. In that way, Solana's confirmation times can be compared apples to apples to block-based systems. The current implementation sets block time to 800ms.

### VDF to PoH
Another difference between PoH and VDFs is that a VDF is used only for tracking duration. PoH's hash chain, on the other hand, includes hashes of any data the application observed. That data is a double-edged sword. On one side, the data "proves history" - that the data most certainly existed before hashes after it. On the other side, it means the application can manipulate the hash chain by changing when the data is hashed. The PoH chain therefore does not serve as a good source of randomness whereas a VDF without that data could. Solana's leader rotation algorithm, for example, is derived only from the VDF height and not its hash at that height.

### Smart Contracts
EVM and EOS’s WASM-based runtimes are all single threaded. One contract at a time modifies the blockchain state. Solana is a runtime that can process tens of thousands of contracts in parallel, using as many cores as are available to the Validator.
Solana transactions describe all the states a transaction will read or write while executing. This not only allows for non-overlapping transactions to execute concurrently, but also for transactions that are only reading the same state to execute concurrently as well.

Examples of on chain programs exist at [Solana Program Library](https://spl.solana.com/)

Projects building EVM in Solana with Berkley Packet Filter virtual machine
[Neon](https://doc.neonlabs.org/)
[Velas](https://github.com/velas/velas-chain)

