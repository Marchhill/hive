# devp2p test suites

This simulator runs devp2p protocol tests. At this time, there are tests for 'eth' and
'discv4'.

The simulator runs all available tests by default.

    hive --sim devp2p

You can select individual suites using hive's `--sim.limit` flag:

    hive --sim devp2p --sim.limit eth

The `eth74` and `eth75` suites test EIP-8512 exchange of EIP-8288 dependency proofs and
EIP-8437 propagation of proof wrappers. Each starts the client on the chain in go-ethereum's
`cmd/devp2p/internal/ethtest/testdata/eip8512`, whose fork environment sets
`HIVE_EIP8288_TIMESTAMP` and `HIVE_AMSTERDAM_TIMESTAMP`, and once more on the standard test
chain, where the client need not offer either version. The `eth74` suite also starts it on
that chain with `HIVE_EIP8288_TIMESTAMP` moved to 2100, so that every block it serves predates
the fork. The `eth75` suite also sets
`HIVE_EIP8288_AGGREGATION=mempool`, which clients map to aggregating their mempool into proof
wrappers, as a node that does not aggregate does not offer eth/75.

These suites live in go-ethereum's `devp2p` tool. Until they land there, build the simulator
from the fork that has them:

    hive --sim devp2p --sim.buildarg geth_repo=https://github.com/Marchhill/go-ethereum.git \
        --sim.buildarg geth_branch=test/eip8288-claims-eth76
