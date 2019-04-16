## Release note for vsc-base 0.5.0

### Breaking changes:
tsTransformSourceFile is now: tsTransformNode.

### Added method

new method **tsCreateNodeVisitor** and type **TsCreateNodeVisitorCallback**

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
const collectDefs = vsc.tsNodeVisitorq((node): undefined => {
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
   log += `${key}: (${arr.size})  ${vsc.toJSONString(arr)}\n`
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


