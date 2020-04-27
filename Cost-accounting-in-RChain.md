## Why I am writing this
There are actually no articles about how RChain cost is working right now. Everybody is using RChain is facing a similar problem -> "How can I be sure that the cost of my deploy is right?". This is a very common question and it is **one of the big reasons related to the success of your deploy**.

## How the cost accounting is working in RChain

### phloLimit and phloPrice

There are two very important parameters in the deploy  -> [`phloLimit` and `phloPrice`](https://github.com/rchain/rchain/blob/676f48fc35d7cb86f0dd9caf10e32b8074765846/models/src/main/protobuf/CasperMessage.proto#L140-L141). These two parameters depends on how much your deploy is going to cost and what is the maximum cost you can tolerate for the deploy. Let's talk about it separately.

In order to demonstrate more accurately, let's use the contract `HelloWorld.rho` below to be an example(it is just a simple example to print "hello world") which the cost is about **`316`**(normally the cost of the contract would be different because of the unfixed length signatures but it is not what we are going to talk about now so let's supposed it is **`316`**  all the time)

```rholang
new stdout(`rho:io:stdout`) in {
  stdout!("hello, world!")
}
```

#### phloPrice
`phloPrice` defines the basic cost of the operations on your deploy. If you deploy the `HelloWorld.rho` contract with `phloPrice=1`, then the system would cost you `1 * 316 ` from your account to execute your deploy. If you deploy the `HelloWorld.rho` contract with `phloPrice=2` then the system would cost you `2 * 316` from your account to execute your deploy. The calculation is pretty straightforward. Normally the validator would pick the deploy with higher phloPrice to propose a block from an economic perspective.

#### phloLimit
`phloLimit` defines the maximum cost you can tolerate in a deploy. The success of your deploy mostly depends on your `phloLimit` parameter. If you deploy the `HelloWorld.rho` contract with `phloLimit=400`, then your deploy would run successfully. If you deploy the `HelloWorld.rho` contract with `phloLimit=200`, then your deploy would fail and all your operations in your deploy would not apply to the network besides the system would charge you all the `phloLimit` cost for computing.

### 3 phases in running a deploy
Besides the `phloLimit` and `phloPrice`, there are 3 phases that would happen in the RChain system when the node picks your deploy and propose a block.

1. precharge
2. user deploy run
3. refund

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
2. because of phase 1, D only has `1,000,000-100,000` left in his wallet so the maximum transfer amount would be `900,000`.
3. refund

