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

It takes **`316 phlo`** to execute `hello.rho`. Normally this number might be slightly different because of non-determinism of parallel execution of the contract code. But this exact code is linear, so it can be safely assumed as **`316 phlo`**.
To see how much `phlo` does it take to execute different rholang operators please refer to https://github.com/rchain/rchain/blob/5407c00474d0b1079d40ec5f2643989b3cbd3488/rholang/src/main/scala/coop/rchain/rholang/interpreter/accounting/Costs.scala#L40

### phloLimit and phloPrice

The cost of the deploy is determined by two parameters -> [`phloLimit` and `phloPrice`](https://github.com/rchain/rchain/blob/676f48fc35d7cb86f0dd9caf10e32b8074765846/models/src/main/protobuf/CasperMessage.proto#L140-L141). Let's talk about them separately.

#### phloPrice
`phloPrice` defines how much `rev` user is willing to pay per each `phlo`. With `phloPrice=1` `hello.rho` cost is `316 rev`, with `phloPrice=2` `hello.rho` cost is `632 rev`. The calculation is pretty straightforward. In general, the more `phloPrice` for the deploy is set, the more validator incentivised to put it in a block as it will get more `rev` per computing cycle. This depends on pricing policy implemented in particular shard. RChain mainnet root shard at the time of writing (27.04.2020) does not make any difference between deploys with different `phlo-price`, so it makes sense to always deploy with `phlo-price=1`

_To find out the minimum phlo price accepted by the validator, gRPC (`DeployService#status`) and HTTP (`/api/status`) methods returns minimum phlo price value._

#### phloLimit
`phloLimit` defines the maximum amount of `phlo` user agrees to spend on the deploy. Validator executes the deploy code and in the process of execution consumes `phlo` bought by deployer. Once it reach `phloLimit`, it hard stops and marks deploy with error status `Out of phlogiston`. So its crucial to put high enough `phlo-limit`. 
As we mentioned, `hello.rho` code requires 316 `phlo` to be executed. So `phloLimit=200` is not sufficient and the deploy execution won't be succesfull.
If `phloLimit` is more than is necessary for deploy code to be executed - the remainder `phlo` is exchanged back to `rev` and refunded to deployers wallet after execution.

### How to predict deploy cost
The general point is that user knows the exact cost of the deploy execution only after it is processed. So before submitting code to mainnet the strategy is to get the cost estimate by running the code on testnet or the node hosted locally. 

### Charging logic
Deploy execution is wrapped into charging logic. For each deploy validator goes through 3 steps:
1. Precharge. Transferring `phloLimit`*`phloPrce` _rev_ from the deployer wallet. 
2. Code execution with consuming of `phlo`.
3. Refund. Sending (`phloLimit`-`phloConsumed`)*`phloPrce` _rev_ , back do deployers wallet. 

### Examples

Let assume user has 0,00001 _REV_ = 1000 _rev_ in his wallet. 

#### Succesfull execution
User submit a deployment with contract `hello.rho` and `phloLimit=500`, `phloPrice=1` to some validator.

1. Validator charges user A wallet with `500 * 1 = 500` _rev_ and exchange them for 500 _phlo_.
2. Validator executes the code and consumes `316` _phlo_.
3. Validator exchanges remaining `500 - 316 = 184` _phlo_ back to `184 * 1` _rev_ and return back to users wallet.
4. Deploy is successful, there are `1000 -  500 + 184 = 684` _rev_ in users wallet.

#### Precharge failure
User submit a deployment with contract `hello.rho` and `phloLimit=500`, `phloPrice=3` to some validator.

1. Validator fails charging users wallet with `500 * 3 = 1500` _rev_.
2. Validator won't execute the code inside deployment, but mark it as [`errored`](https://github.com/rchain/rchain/blob/dev/models/src/main/protobuf/CasperMessage.proto#L149).
3. Validator won't execute refund.
4. Deploy failed, users wallet balance unchanged.

#### phloLimit is too small
User submit a deployment with contract `hello.rho` and `phloLimit=200`, `phloPrice=3` to some validator.

1. Validator charges user A wallet with `200 * 3 = 600` _rev_ and exchange them for 200 _phlo_.
2. Validator starts executing deploy code, consumes all `phlo` available but does not complete execution, as there is more `316`-`200`=`116` _phlo_ required for this piece of code to execute. So deploy failed.
3. Validator consumed all `phlo`, there is nothing to refund.
4. Deploy failed, user balance is `1000`-`600`=`400` _rev_

The last example shows that for user it's crucial to provide high enough `phloLimit` as validator won't refund user for computing cycles being executed even if it did not finish the code execution. 

### Notice about REV transfers

**Precharge affects the wallet balance before actual transfer is executed.** 
So if User has e.g. 1000 _rev_ in a wallet and submit the code that does REV transfer with `phloLimit=200`, `phloPrice=3`, it has only `1000`-`200`*`3`=`400` _rev_ available for this transfer.
