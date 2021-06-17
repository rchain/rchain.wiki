* RNode ships with the command to dump DAG that is visible to node in [dot format](https://graphviz.org/).

`rnode vdag --depth ${put here max number of blocks you need to see in the DAG} > vdag.dot`

* Having .dot description, png image can be rendered using [Graphvis](https://graphviz.org/)

`dot -Tpng vdag.dot > vdag.png`