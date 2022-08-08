[Mockito](https://github.com/mockito/mockito-scala) is a powerful library for creating unit tests. It allows you to easily create mock objects, return constant values, set the logic of method behavior, track method calls and their arguments. Mock tests are cleaner and much faster (see [PR #3787](https://github.com/rchain/rchain/pull/3787)).

Here is a brief reference in addition to the main documentation on using the library.

### Short guide to using mockito

1. Mockito has [Idiomatic Mockito](https://github.com/mockito/mockito-scala#idiomatic-mockito) - convinient way to implement mocks.

2. [Add `with IdiomaticMockito`](https://github.com/rchain/rchain/blob/433411b20747bc0e8d5a40b257319f2f78cbf148/casper/src/test/scala/coop/rchain/casper/api/BlockQueryResponseAPITest.scala#L40) to your test class if you want to implement a method whose result is **not wrapped** in an F-context

```scala
trait Foo[F[_]] {
  def bar: String
  def bar(v: Int): F[Int]
}
val aMock = mock[Foo]

aMock.bar returns "hello"
```

3. [Add `with IdiomaticMockitoCats`](https://github.com/rchain/rchain/blob/433411b20747bc0e8d5a40b257319f2f78cbf148/casper/src/test/scala/coop/rchain/casper/api/BlockQueryResponseAPITest.scala#L41) to your test class if you want to implement a method whose result is **wrapped** in an F-context

```scala
aMock.bar(*) returnsF 5
// or without IdiomaticMockitoCats
aMock.bar(*) returns 5.pure[F]
```

4. If you need to add more complex logic to simulate more than just a constant value, you can [use `answers`](https://github.com/rchain/rchain/blob/433411b20747bc0e8d5a40b257319f2f78cbf148/casper/src/test/scala/coop/rchain/casper/api/BlocksResponseAPITest.scala#L164-L173)

```scala
val bds = mock[BlockDagStorage[F]]

bds.insert(*, *) answers { (bmd: BlockMetadata, bm: BlockMessage) =>
  // you can put here any complex logic, e.g. updating shared state
}
```

5. If you want to count method invocations related to a particular code, you should first reset the counters [by calling `clearInvocations`](https://github.com/rchain/rchain/blob/433411b20747bc0e8d5a40b257319f2f78cbf148/casper/src/test/scala/coop/rchain/casper/api/BlocksResponseAPITest.scala#L98). Don't use the `reset` function for this, as it resets the implementations of the mock object's methods

```scala
implicit val (blockStore, blockDagStorage, runtimeManager) = createMocks[Task]

for {
  genesis        <- createDagWith8Blocks(blockStore, blockDagStorage)
  blockApi       <- createBlockApi[Task](genesis.shardId, maxBlockLimit)

  _              = Mockito.clearInvocations(blockStore, blockDagStorage)

  blocksResponse <- blockApi.getBlocks(10)
} yield { ... }
```

6. If you want to implement more complex argument validation logic, you can [use `ArgCaptor`](https://github.com/rchain/rchain/blob/fe4c9628b960607a79616abcef8c8eab83a1326e/casper/src/test/scala/coop/rchain/casper/batch2/BlockReceiverEffectsSpec.scala#L138-L140)

```scala
val bsContainsCaptor = ArgCaptor[Seq[BlockHash]]
bs.contains(bsContainsCaptor) wasCalled 3.times
bsContainsCaptor.values should contain allOf (Seq(a1.blockHash), Seq(a2.blockHash))
```

### The mock creation technique

1. create a derivative class, which in the constructor takes a real instance of the object, for example
```scala
class BlockStoreLog[F[_]: Sync](val inst: BlockStore[F]) extends BlockStore[F] {
...
}
```
2. generate with IDE all class methods
3. implement methods with logging of arguments and results
```scala
def logInOut[F[_]: Sync, A, B](name: String, args: A, block: => F[B]): F[B] =
    for {
      _   <- Sync[F].delay(print(s"$name: $args -> "))
      res <- block
      _   <- Sync[F].delay(println(res, "\n"))
    } yield res

def get(keys: Seq[BlockHash]) = logInOut("get", keys, bs.get(keys))
```

This simple python code can helps to generate methods implementation
```python
import re

cl = """
<copy-paste class from IDE here>
class  RuntimeManagerLog[F[_]: Sync](val inst: RuntimeManager[F]) extends RuntimeManager[F] {
...
}
"""

lines = []
for line in cl.split('\n'):
    funNameMatch = re.findall(r'(?<=def )\w+', line)
    if funNameMatch:
        funName = funNameMatch[0]
        args = ', '.join(re.findall(r'(?<=[(| ,])\w+(?=:)', line))
        line = line.replace('???', f'logInOut("{funName}", ({args}), inst.{funName}({args}))')
    lines.append(line)
print('\n'.join(lines))
```

4. use this new class in tests
```scala
implicit val bs = new BlockStoreLog[Task](node.blockStore)
```
5. run tests and collect log results. It can help to find out called methods and implement it in mock.
