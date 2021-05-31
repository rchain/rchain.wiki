# The philosophy of RChain node architecture

This is a quick guide to RChain node (RNode) architecture and overview of the source code. It is meant for developers who wants to contribute in the core development but also for everyone who wants to know deeper understanding of Rholang implementation and the use of Scala in the functional style.

**DRAFT NOTICE: Some parts of the document are incomplete or work in progress.**

## Rholang

Rholang is higher-order concurrent language based on rho-calculus.

*TODO: more about Rholang with simple examples.*

## Overview of implementation

This repository contains the source code of Rholang implementation in Scala. It consist of three main projects **Rholang**, **RSpace** and **Casper**.

### Rholang

**Rholang syntax** is defined with [BNFC grammar][rholang-bnfc] from which Java parser is generated in `./rholang/main/src/java/` directory (defined as sbt build task `bnfc:generate`).

**Rholang source code** supplied in a deploy is parsed and AST is processed in [normalize][normalize] definitions and transformed to [Rholang types][rholang-proto] defined currently in protobuf.

The main file for the **evaluation of normalized Rholang term**, the `Par` top level object, is in `Reduce` implementation with [eval][eval-reducer] as the entry point.
**Reducer** is directly dependent on **RSpace** to read data needed for evaluation and to save the result back.
The main operations in reducer are [substitution][substitute], [sorting][sorting] and [cost accounting][cost] of Rholang terms.

[rholang-bnfc]: https://github.com/rchain/rchain/blob/d32937402/rholang/src/main/bnfc/rholang_mercury.cf

[normalize]: https://github.com/rchain/rchain/blob/e29783d2e7/rholang/src/main/scala/coop/rchain/rholang/interpreter/compiler/normalize.scala

[rholang-proto]: https://github.com/rchain/rchain/blob/382576eb90/models/src/main/protobuf/RhoTypes.proto

[substitute]: https://github.com/rchain/rchain/blob/fa9e62e285/rholang/src/main/scala/coop/rchain/rholang/interpreter/Substitute.scala

[sorting]: https://github.com/rchain/rchain/blob/2b9dc428073b1/models/src/main/scala/coop/rchain/models/rholang/sorter/Sortable.scala

[cost]: https://github.com/rchain/rchain/blob/dd95fb0f01/rholang/src/main/scala/coop/rchain/rholang/interpreter/accounting/Costs.scala

[eval-reducer]: https://github.com/rchain/rchain/blob/6dd06305020/rholang/src/main/scala/coop/rchain/rholang/interpreter/Reduce.scala#L150

### RSpace

**RSpace** is an implementation of [**tuple space**][tuplespace]. It has two basic operations, **produce** and **consume** called as a result of the reducer (Rholang) execution.

The implementation of RSpace is split in three files. Base abstract definition is in [RSpaceOps][rspace-base] class with two uses, [RSpace][rspace-play] for the main execution and [ReplayRSpace][rspace-replay] used for execution validation in replay and it's constrained by the execution trace produced with `RSpace` variant.

RSpace uses databases for _Produce_ and _Consume_ operations but it also include database for channels used in multiple consumes (_Joins_).
Together with these three operations, RSpace has [in memory cache][hot-store] (HotStore), [pattern matching][matcher], [serialization][rspace-codecs], [hashing][rspace-hashing] and [history store][rspace-history] (Merkle key-value store).

[tuplespace]: https://github.com/rchain/rchain/blob/f7f7bab0dc/rspace/src/main/scala/coop/rchain/rspace/Tuplespace.scala#L5

[hot-store]: https://github.com/rchain/rchain/blob/56c811cead/rspace/src/main/scala/coop/rchain/rspace/HotStore.scala#L56

[matcher]: https://github.com/rchain/rchain/blob/01fd4e54ff1/rspace/src/main/scala/coop/rchain/rspace/SpaceMatcher.scala

[rspace-base]: https://github.com/rchain/rchain/blob/dd95fb0f0/rspace/src/main/scala/coop/rchain/rspace/RSpaceOps.scala#L23

[rspace-play]: https://github.com/rchain/rchain/blob/dd95fb0f0/rspace/src/main/scala/coop/rchain/rspace/RSpace.scala#L24

[rspace-replay]: https://github.com/rchain/rchain/blob/dd95fb0f0/rspace/src/main/scala/coop/rchain/rspace/ReplayRSpace.scala#L22

[rspace-codecs]: https://github.com/rchain/rchain/blob/01c4a1e6d2/rspace/src/main/scala/coop/rchain/rspace/serializers/ScodecSerialize.scala#L28

[rspace-hashing]: https://github.com/rchain/rchain/blob/44d449882/rspace/src/main/scala/coop/rchain/rspace/hashing/Blake2b256Hash.scala

[rspace-history]: https://github.com/rchain/rchain/blob/dd95fb0f014/rspace/src/main/scala/coop/rchain/rspace/history/HistoryInstances.scala#L22

### Casper

**Casper** project contains a **blockchain** implementation with the **Casper consensus** protocol.
The consensus uses [**Proof of Stake**][casper-pos] algorithm written as a **smart contract in Rholang**.

Block processing (validation) is in [MultiParentCasperImpl][casper-multi-parent] class which contains the main logic for block processing (validation). Block creation is in [BlockCreator][casper-block-creator] class together with the [Proposer][casper-proposer].

Execution of deploys (Rholang code) is managed via [RuntimeManager][casper-rm] which spawns **Rholang Runtime** instances. [Rholang Runtime][casper-rho-runtime] is connection to **Rholang** and **RSpace** projects and can create a checkpoint which is then used as a new state in block creation and validation.

[casper-pos]: https://github.com/rchain/rchain/blob/44eb119455/casper/src/main/resources/PoS.rhox#L25

[casper-multi-parent]: https://github.com/rchain/rchain/blob/afdeee0b89/casper/src/main/scala/coop/rchain/casper/MultiParentCasperImpl.scala#L50

[casper-block-creator]: https://github.com/rchain/rchain/blob/560a7d8fb4/casper/src/main/scala/coop/rchain/casper/blocks/proposer/BlockCreator.scala#L39

[casper-proposer]: https://github.com/rchain/rchain/blob/11203d46739/casper/src/main/scala/coop/rchain/casper/blocks/proposer/Proposer.scala#L39

[casper-rm]: https://github.com/rchain/rchain/blob/7cf3767115435c/casper/src/main/scala/coop/rchain/casper/util/rholang/RuntimeManager.scala#L69

[casper-rho-runtime]: https://github.com/rchain/rchain/blob/dd95fb0f014a/rholang/src/main/scala/coop/rchain/rholang/interpreter/RhoRuntime.scala#L35

### Other projects

The Casper project is little overloaded with implementations which could be in Node project e.g. reference to LMDB via _shared_ project. Refactoring and cleanup is in progress and the idea is to create SDK project with definition of the protocol, serialization, hashing and etc. to be as a reference for easier implementation in other languages.

### Node (RNode entry point)

The **Node** project contains [**main**][node-main] function and it's the point where instances (mostly) are created.

[node-main]: https://github.com/rchain/rchain/blob/45f5d2a4c1c/node/src/main/scala/coop/rchain/node/Main.scala#L38

*TODO: more details about shared and helper projects.*

## Tests

Here are examples of a few tests that runs overall functionality of RNode and Rholang.

**Casper project tests** which executes Rholang but also involves block creation (replay) and depends on creation of genesis block as part of test execution.
**Rholang project tests** which are smaller in scope with Rholang execution only.

### Casper tests:
- [succeed if given enough phlos for deploy][test-casper-create-block] - execute deploy and create a block
- [perform the most basic deploy successfully][test-casper-create-replay-block] - execute deploy, create a block and replay the block

[test-casper-create-block]: https://github.com/rchain/rchain/blob/53578aa8c5/casper/src/test/scala/coop/rchain/casper/batch1/MultiParentCasperDeploySpec.scala#L58

[test-casper-create-replay-block]: https://github.com/rchain/rchain/blob/b0e49ab3e6e/casper/src/test/scala/coop/rchain/casper/batch1/MultiParentCasperSmokeSpec.scala#L20

For more detailed logging in Casper tests, [logback config][test-logback] level can be set to `info`.

[test-logback]: https://github.com/rchain/rchain/blob/eaf2db7bc7abb6/casper/src/test/resources/logback-test.xml#L18

### Rholang tests:
- [basic Rholang][test-rholang] - execution of Rholang term
- [stack safety tests][test-rholang-stack-safety] - Rholang execution with more heavy operations like deeply nested terms or string concatenation (recursion limit can be increased to increase the load)

[test-rholang]: https://github.com/rchain/rchain/blob/5a9b6d418/rholang/src/test/scala/coop/rchain/rholang/InterpreterSpec.scala#L55

[test-rholang-stack-safety]: https://github.com/rchain/rchain/blob/5a9b6d418ebb4c/rholang/src/test/scala/coop/rchain/rholang/StackSafetySpec.scala#L45