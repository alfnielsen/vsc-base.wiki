## Release note for vsc-base 0.6.1

### Breaking changes:
maxDepthReplacer has lost Optional params: 'currentLevel: number = 0'
This is because it now uses the new objectWalker internally.

### Added method
New method for walking and mutating objects: **objectWalker**

The new objectWalker method is primary a debug/logging tool.

It walks trough an object children and create a deep clone of the object.

The objectWalker is now the base for keyValueReplacer og maxDepthReplacer.

```ts
export const keyValueReplacer = (obj: unknown, key: string, newValue: any): any => {
   const walkedObj = vsc.objectWalker(obj, (state) => {
      if (state.key === key) {
         state.replace(newValue)
      }
   })
   return walkedObj
}
export const maxDepthReplacer = (obj: unknown, maxDepth: number): any => {
   const walkedObj = vsc.objectWalker(obj, (state) => {
      if (state.depth >= maxDepth) {
         state.replace(
            Array.isArray(state.ancestors[0])
               ? `[vsc: maxDepth ${maxDepth} reached - Array]`
               : `[vsc: maxDepth ${maxDepth} reached - Object]`
         )
      }
   })
   return walkedObj
}
```

The objectWalker take an object to walk,
(Goes trough each object property/array item, and repeat this if the item is an object or array)

It applies the callback for each item (child) which is called with a state object.

The state object contains for state values for the current iteration,
and a replace method for replacing the current item (child), and a stop method.

```ts
interface ObjectWalkerCallbackState {
   /**
    * The current child. (Any type)
    */
   obj: any,
   /**
    * The key for this child (a string if its in an object, a number if its in a list)
    */
   key: string | number,
   /**
    * The depth is how many step down an ancestor tree the iteration currently is in.
    */
   depth: number,
   /**
    * List with the ancestors (object or array)
    */
   ancestors: (object | Array<any>)[],
   /**
    * List with the ancestors keys (string for object, number for array item)
    */
   ancestorKeys: (string | number)[]
   /**
    * Replace the current child in parent object/array
    */
   replace: (val: any) => void,
   /**
    * Stop the recursive iteration in the walker. \ 
    * Everything stops after calling this method. \
    * The return object (which is copying itself from the original method), \
    * will only be fill with properties until the point of the stop call.
    */
   stop: () => void,
}
```


## Release note for vsc-base 0.5.0

### Breaking changes:
tsTransformSourceFile is now: tsTransformNode.

### Added method

new method **tsCreateNodeVisitor** and type **TsNodeVisitorCallback**

This is almost identical to tsCreateTransformer,
except it only accepts a void returment because it dont repplace any nodes.

This is used for collecting data without replacing any nodes,

> It still need to be run through the vsc.tsTransform (To compile a node from the source and get the correct context like compiler options etc.)

```ts
const vscMethod = `
/**
 * @description 
 * Generate relative path between two paths.
 * @see http://vsc-base.org/#getRelativePath
 * @param fromPath
 * @param toPath
 * @vscType Raw
 * @oneLineEx const relativePath = vsc.getRelativePath(fromPath, toPath)
 * @testPrinterArgument
 { 
 fromPath: 'c:/somefolder/sub1/sub2/someFile.js',
   toPath: 'c:/somefolder/other/someFile.js'
}
* @testPrinter (args, printResult) => {
const relativePath = vsc.getRelativePath(args.fromPath, args.toPath)
printResult(relativePath)
}
* @dependencyInternal sharedPath, splitPath, subtractPath
* @returns string
*/
export const getRelativePath = (fromPath: string, toPath: string): string => {
  const _sharedPath = vsc.sharedPath(fromPath, toPath)
  const [fromDir] = vsc.splitPath(fromPath)
  const [toDir] = vsc.splitPath(toPath)
  const fromPathDownToShared = vsc.subtractPath(fromDir, _sharedPath)
  let toPathDownToShared = vsc.subtractPath(toDir, _sharedPath)
  const backPath = fromPathDownToShared
    .split(/\//)
    .map(_ => '../')
    .join('')
  const relativePath = backPath + toPathDownToShared
  return relativePath
}

`
// The data we want to collect:
const dependencyList = {
   vsc: new Set<string>(),
   ts: new Set<string>(),
   fs: new Set<string>(),
   vscode: new Set<string>(),
}
// Find all Call Expressions, test if they use any of: vsc, ts, fs or vscode
const collectDefs = vsc.tsCreateNodeVisitor((node) => {
   if (!ts.isCallExpression(node)) { // is call expression
      return
   }
   const expression = node.expression;
   const content = expression.getText();
   for (const [key, list] of Object.entries(dependencyList)) {
      const matcher = `${key}.`;
      if (content.indexOf(matcher) === 0) { // <-- Collect data is it match 
         const val = content.substr(matcher.length)
         list.add(val) // <-- Use Set to avoid duplicates
      }
   }
});
// Run transformer
vsc.tsTransform(vscMethod, [collectDefs]);
// Print result:
for (const [key, arrSet] of Object.entries(dependencyList)) {
   const arr = [...arrSet] // convert to array (from set)
   log += `${key}: (${arr.length})  ${vsc.toJSONString(arr)}\n`
}
/*
vsc: (3)  [
  "sharedPath",
  "splitPath",
  "subtractPath"
]
ts: (0)  []
fs: (0)  []
vscode: (0)  []
*/

````


## Release note for vsc-base 0.4.0

### Breaking changes:

Ts methods has been rename.
Most important is loadTsModule which is now tsLoadModule.

_For internal code_
_All methods that uses ts api is now moved to their own file in the base of the project_
_(Note: All development of vsc-base is done in vsc-script project! )_

### Add new method for using ts api
vsc-base now has tsTransform which takes a string (typescript code) and transform it to a new string (typescript code).
It tsTransform uses transformers created with tsCreateTransformer and tsCreateRemoveNodesTransformer:

```ts
const updateCode = vsc.tsTransform(code, [transformer1, transformer2])
````

This enable precise and good ways to transform code (instead of using RegExp).


