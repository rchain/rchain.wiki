# Introduction

Currently, there are two kinds of nodes in the network and provide different services for the users.

1. Read-only node
2. Validator node

The differences between these two kinds of nodes are in the exposed API, details see below.

| Function(API) | Read-only     | Validator  |
| ------------- |:-------------:| -----:|
| deploy|No|Yes|
| exploratory_deploy|Yes|No|
| propose a block| No|Yes|
| getEventByHash|Yes|No|
| getBlock|Yes|Yes|
|visualizeDag| Yes|Yes|
|getblocks|Yes|Yes|
|getBlocksByHeights|Yes|Yes|
|bondStatus|Yes|Yes|
|isFinalized|Yes|Yes|
|lastFinalizedBlock|Yes|Yes|
|previewPrivateNames|Yes|Yes|
|findDeploy|Yes|Yes|
|listenForContinuationAtName|Yes|Yes|
|listenForDataAtName|Yes|Yes|
|showMainChain|Yes|Yes|


## How to start a validator node
Ask the [RChain coop](https://rchain.coop/) to be in the staking validator.

## How to start a read-only node

Starting a rnode without providing pu and connect to the rchain mainnet network.