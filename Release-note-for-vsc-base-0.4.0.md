## Release note for vsc-base 0.4.0


### Breaking changes:

Ts methods has been rename.
Most important is loadTsModule which is now tsLoadModule.

_For internal code_
_All methods that uses ts api is now moved to their own file in the base of the project _
_(Note: All development of vsc-base is done in vsc-script project! )_

### Add new method for using ts api
vsc-base now has tsTransform which takes an string (typescript code) and transform it to a new string (typescript code).
It tsTransform uses transformers created with tsCreateTransformer and tsCreateRemoveNodesTransformer:

```ts
const updateCode = vsc.tsTransform(code, [transformer1, transformer2])
````

This enable precise and good ways to transform code (instead of using RegExp).


