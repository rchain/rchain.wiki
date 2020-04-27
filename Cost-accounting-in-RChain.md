## Whats the purpose if this page
This page aims answering the following questions:
* how to estimate potential cost of the deployment?
* how to make sure deployer wallet was charged correctly?

### Phlogiston 
RChain adopted a notion of a `Phlogiston` from early chemical theory as the resource that backs computing power of the decentralised computer. For the sake of brevity it is called `Phlo`. To execute code on the computer, user should provide phlogiston which is metaphorically transition into computing. 
Phlogiston is bought with REV in process of submitting deploy, so `phlo` price is measured in `REV` and that's why `REV` has value. `REV` has 8 decimals, so minimal price per `phlo` can be 10E-8 *REV* (10 _nanoREV_). Let 10E-8 *REV* = 1 *rev*.

## How is the RChain Cost Accounting working
For demonstration purpose in this article the following contract that prints "hello world" into stdout is used. Let us call it `hello.rho`.

```rholang
new stdout(`rho:io:stdout`) in {
  stdout!("hello, world!")
}
```

It takes **`316 phlo`** to execute `hello.rho`. Normally this number might be slightly different because of non-determinism of parallel execution of the contract code. But this exact code is linear, so wit can be safely assumed as **`316 phlo`**.
To see how much `phlo` does it take to execute different rholang operators please refer to https://github.com/rchain/rchain/blob/5407c00474d0b1079d40ec5f2643989b3cbd3488/rholang/src/main/scala/coop/rchain/rholang/interpreter/accounting/Costs.scala#L40

### phloLimit and phloPrice

The cost of the deploy is determined by two parameters -> [`phloLimit` and `phloPrice`](https://github.com/rchain/rchain/blob/676f48fc35d7cb86f0dd9caf10e32b8074765846/models/src/main/protobuf/CasperMessage.proto#L140-L141). Let's talk about them separately.

#### phloPrice
`phloPrice` defines how much `rev` user is willing to pay per each `phlo`. With `phloPrice=1` `hello.rho` cost is `316 rev`, with `phloPrice=2` `hello.rho` cost is `632 rev`. The calculation is pretty straightforward. In general, the more `phloPrice` for the deploy is set, the more validator incentivised to put it in a block as it will get more `rev` per computing cycle. This depends on pricing policy implemented in particular shard. RChain mainnet root shard at the time of writing (27.04.2020) does not make any difference between deploys with different `phlo-price`, so it makes sense to always deploy with `phlo-price=1`

#### phloLimit
`phloLimit` defines the maximum amount of `phlo` user agree to spend on the deploy. Validator executes the deploy code and in the process of execution consumes `phlo` bought by deployer. Once it reach `phloLimit` limit, it hard stops and marks deploy with error status `Out of phlogiston`. So its crucial to put high enough `phlo-limit`. 
As we mentioned, `hello.rho` code requires 316 `phlo` to be executed. So `phloLimit=200` is not sufficient and the deploy execution won't be succesfull.
If `phloLimit` is more than is necessary for deploy code to be executed - the remainder `phlo` is exchanged back to `rev` and refunded to deployers wallet after execution.

### How to predict deploy cost
The general point is that user knows the exact cost of the deploy execution only after it is processed. So before submitting code to mainnet the strategy is to get the cost estimate by running the code on testnet or the node hosted locally. 

### 3 phases of running a deploy
Cost accounting process consists of 3 stages

1. Precharge
2. User deploy execution with consuming of `phlo` 
3. Refund

The **`precharge`** above is another important cost stage you have to understand.  

#### Normal cost case
Let's supposed that user A has a wallet in RChain which contains 1000. User A deploys the `HelloWorld.rho` with `phloLimit=500` and `phloPrice=1`to the network and the validator picks his deploy and proposes.

1. The validator would `precharge` user A's wallet with amount `500 * 1(phloLimit* phloPrice) = 500`
2. The validator would execute the `HelloWorld.rho` contract and get a cost with `316`
3. After the execution of the contract, there are `500 - 316 = 184` remains from precharge and then refund back to user A's wallet.
4. After all the execution above,  there are `1000 -  500 + 184 = 684` remains in A's wallet.

That is the normal successful case above. 

#### Failing precharge cost case
Let's take another case that user B has a wallet in RChain which contains 1000. User B deploys the `HelloWorld.rho` with `phloLimit=500` and `phloPrice=3`to the network and the validator picks his deploy and proposes.

1. The validator would `precharge` user B's wallet with amount `500 * 3 (phloLimit* phloPrice) =1500`, but because B's wallet only has 1000 so the precharge phase failed and the validator marks the deploy as [`errored`](https://github.com/rchain/rchain/blob/dev/models/src/main/protobuf/CasperMessage.proto#L149).
2. The validator won't execute the user deploy.
3. The validator won't execute the refund.
4. After all the execution above, there are still 1000 remains in B's wallet.

#### Failing user deploy case
Let's take another case that user C has a wallet in RChain which contains 1000. User C deploys the `HelloWorld.rho` with `phloLimit=200` and `phloPrice=3`to the network and the validator picks his deploy and proposes.

1. The validator would `precharge` user C's wallet with amount `200 * 3 (phloLimit* phloPrice) =600`.
2. The validator would execute the `HelloWorld.rho` but failed with `insufficient fund` because the `HelloWorld.rho` costs `316` which is higher than `phloLimit` and the validator would take all the fee `600`.
3. The validator won't refund back to C's wallet because all the fees are taken in phase 2.
4. After all the execution above, there are `1000 - 600 = 400` remains in C's wallet.

These 3 cases cover most of the user cases with different `phloPrice` and `phloLimit` parameters.

### Another thing should be noticed

The `transfer` operation is the most basic use case in the RChain wallet. You have to be careful that the precharge phase would actually affect the total amount of money you try to transfer.

Suppose that D has a wallet which has 1,000,000 and he wants to transfer his money to E. If D deploys the transfer contract with `phloLimit=100,000`  and `phloPrice=1`, the maximum money he can transfer in the user is `900,000` because the transfer contract is a user deploy happens after `precharge`.

1. The validator would precharge D `100,000 * 1` 
2. because of phase 1, D only has `1,000,000-900,000` left in his wallet so the maximum transfer amount would be `900,000`.
3. refund

