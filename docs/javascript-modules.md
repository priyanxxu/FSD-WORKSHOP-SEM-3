# JavaScript Modules in Node.js

Node.js supports two common module systems: CommonJS and ECMAScript modules (ESM).

## CommonJS

CommonJS uses `require()` to load modules and `module.exports` to share code.

```js
const path = require('path');

module.exports = {
  join: path.join
};
```

It is commonly used in files with the `.cjs` extension or projects configured with `"type": "commonjs"`.

## ECMAScript modules

ES modules use `import` and `export`.

```js
import path from 'node:path';

export function joinPath(...parts) {
  return path.join(...parts);
}
```

They are enabled with the `.mjs` extension or `"type": "module"` in the nearest `package.json`.

## Important differences

| CommonJS | ES modules |
| --- | --- |
| `require()` | `import` |
| `module.exports` | `export` |
| Traditionally synchronous loading | Static imports are resolved by the module loader |
| `__dirname` is available in CommonJS | Use `import.meta.url` with `fileURLToPath` to derive a directory |

Do not mix module syntax casually. Check the package configuration before copying code from one workshop folder to another.
