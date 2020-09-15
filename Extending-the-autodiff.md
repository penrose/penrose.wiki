_Note: This page is a WIP_

To add a new operation:

* Add a new top-level definition with its name in `Constraints`
* With whatever name you gave the operation (e.g. `add` as `+`), add its computational definition in `opMap`
* Check the arity of the operation and add the appropriate code generation (to JS) in `traverseGraph`