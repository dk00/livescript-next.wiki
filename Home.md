# livescript-next

Enable latest ES features for LiveScript.

## What's new

- [x] Module

`import` to `this` at top scope is compiled to module import instead, importing to other variables or at inner scope is unchanged. `import name` was compiled to `import$(this, name)`, but this doesn't make sense when using modules, since  `this` points to `undefined` at top scope.

```ls
import name, name1, name2: alias
import module: {name0, name1: alias1}
```

```js
import name from "name";
import name1 from "name1";
import alias from "name2";

import { name0, name1 as alias1 } from "module";
```
`export` compiles to ES module `export`, the result works like the original when converted to common js module.
The only exception is exporting named object literals, this compiles to `export from` instead.
```ls
export {name0, name1}
export default: name, alias: name
export external: {selected, alias1: another}
```

```js
export { name0, name1 };
export { name as default, name as alias };
export { selected, another as alias1 } from "external";
```

- [x] Destructing assignment and parameters

Array/object destructing is converted to its ES equivalent.
```ls
[a, b: {c: [d, e: f: g]}] = h
```

```js
let a, d, g;
[a, {
  b: {
    c: [d, {
      e: {
        f: g
      }
    }]
  }
}] = h;
```

Function parameters, default values and splats are also converted to modern version:
```ls
function repack [a, [b=2]] ...c
  [a, ...c, b]
```

```js
function repack([a, [b = 2]], ...c) {
  return [a, ...c, b];
}
```

- [ ] `async`/`await`

An async function is a function uses await.

`--harmony` flag should be passed to node 7 to enable this feature.

```ls
->
  data = await <| await fetch \https://api.github.com/gists/public .json!
```

```js
(async function () {
  let data;
  return data = await (await fetch("https://api.github.com/gists/public")).json();
});
```

- [ ] External helpers

Helper functions are replaced with builtin functions.
```ls
a <<< b
```

```js
Object.assign(a, b)
```

- [x] Statement completion value

Result of statements and automatic return are converted to `do` expression, no need to use temporary variables.
```ls
function a b, c
  d = if b then 0
  if c
    d
  else
    1
```

```js
function a(b, c) {
  let d;
  d = do {
    if (b) {
      0;
    }
  };
  return do {
    if (c) {
      d;
    } else {
      1;
    }
  };
}
```

- [ ] Block scope
- [ ] Arrow Functions