# livescript-next

Convert LiveScript to babel and enable latest ES features.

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

Array/object destructing is converted to new ES syntax.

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

- [ ] External helpers
- [ ] Rest and spread operator
- [ ] Block scope
- [ ] Arrow Functions
- [ ] `async`/`await`