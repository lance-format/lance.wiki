# I/O Execution

`Lance` creates an execution plan to serve each scan / search request. An execution plan is a graph of execution node.


### Execution Node Contract.


|  Execution Node       | Input Schema | Output Schema |
| ----------    | ----------| ------------|
| Scan | N/A | `columns` |
| Filter | any | `input schema` + `columns in filters` |
| KNNFlatExec | any | `input schema` + `{"scores"}` |
| KNNIndexExec | N/A | `{"score", "_rowid"}`