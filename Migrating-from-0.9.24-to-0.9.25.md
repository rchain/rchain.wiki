RNode release 0.9.25 introduces breaking changes related to configuration.

Therefore there is high chance that old `rnode.conf` and CLI options won't work.

The explanation and logic behind new configuration outlined below.

### RChain Protocol Node (RNode server): `rnode run <run-options>`

Options can be configured as well via HOCON file, defaults are in [reference file](https://github.com/rchain/rchain/blob/bbcb7d96658a1b064337cfcbd3fc989a1dc30f9e/node/src/main/resources/defaults.conf). For available options please see `rnode help` and reference file.
If unknown options are found, node will throw an error and print unknown options, so please take this int account when updating to release 0.9.25.

### RChain Protocol Client (Rnode CLI): `rnode <api-options> <api-endpoint-name> <api-endpoint-args>`
For options available please refer to `rnode help`