![primitive-parser](./assets/heading.svg)

[![npm version](https://img.shields.io/npm/v/primitive-parser?color=green&label=version)](https://www.npmjs.com/package/primitive-parser)
[![license](https://img.shields.io/github/license/horatiuvlad/primitive-parser)](./LICENSE)
[![coverage](https://img.shields.io/codecov/c/github/horatiuvlad/primitive-parser)](https://app.codecov.io/gh/horatiuvlad/primitive-parser)

**Check that an unknown value is a string, boolean, integer, float or plain object, and get it back with the right TypeScript type.** You can also turn strings into numbers or booleans. Each function returns the value (or, for the `FromString` functions, the converted number or boolean) when it matches and `undefined` when it does not, so it never throws.

It has no dependencies, ships typed, and works in Node.js and in browsers (CommonJS, ES module and UMD builds). The UMD build is 1.5 kB minified and 0.55 kB gzipped (measured on version 1.1.2).

## Who it is for

Use it when you receive untyped data (route parameters, query strings, form fields, `JSON.parse` results, event payloads) and want to narrow it to a primitive in one call.

It is not a schema validator. It does not check the shape of an object, arrays, dates or nested values. If you need those, use a schema library such as [Zod](https://zod.dev).

## Status

This is a small library from 2022. The last release is 1.1.2 (7 June 2022) and the last commit is from the same month. Nothing in it depends on other packages, so it keeps working, but it is not under active development, and its build tooling (Jest 28, TypeScript 4.7, CI on Node 14 and 16) is from that year. The tests do pass on Node 22.

## Install

You need Node.js and either yarn or npm. The compiled code uses `Number.isInteger` and `Number.isFinite`, so it needs a browser or runtime that has them (no Internet Explorer).

```sh
yarn add primitive-parser
```

With npm, add `--ignore-scripts`:

```sh
npm install --ignore-scripts primitive-parser
```

Without that flag, npm 10 fails with `sh: 1: husky: not found` and exit code 127. The published package still runs `husky install` as a `postinstall` script, and `husky` is a development tool that your project does not have. Yarn 1 installs it without complaint.

## Try it

This runs against the published package:

```js
const { getPositiveIntegerFromString, getBooleanFromString } = require('primitive-parser')

console.log(getPositiveIntegerFromString('42')) // 42
console.log(getPositiveIntegerFromString('-1')) // undefined
console.log(getBooleanFromString('TRUE')) // true
console.log(getBooleanFromString('yes')) // undefined
```

## Examples

### Keep bad route parameters out of your handlers

Route parameters are always strings, so use the `FromString` variant:

```ts
import express from 'express'
import { getPositiveIntegerFromString } from 'primitive-parser'

const app = express()

app.get('/users/:id', (req, res) => {
  const id = getPositiveIntegerFromString(req.params.id)
  if (id === undefined) {
    return res.sendStatus(400)
  }

  // From here on, `id` is typed as `number`.
  res.json({ id })
})
```

### Read a field from an event you do not control

`getObject` returns the value typed as `object`, so you cannot read a property from it directly. Cast it to the shape you expect, then check the field:

```ts
import { getObject, getString } from 'primitive-parser'

const readValue = (event: unknown): string | undefined => {
  const payload = getObject(event) as { value?: unknown } | undefined
  return getString(payload?.value)
}

readValue({ value: 'hello' }) // "hello"
readValue({ value: 42 }) // undefined
readValue(null) // undefined
```

Compare with `!== undefined` rather than checking for truthiness: an empty string is a valid string, and `!''` is `true`.

## Functions

Every function takes `value: unknown` and returns the type shown, or `undefined`. The `FromString` variants accept only strings and reject the already-converted type, so `getIntegerFromString(1234)` is `undefined`. The [test file](./test/index.test.ts) lists every case.

| Function | Returns the value when | Examples |
| --- | --- | --- |
| `getString` | it is a string | `'foo'` gives `'foo'`; `1` gives `undefined` |
| `getBoolean` | it is `true` or `false` | `true` gives `true`; `'true'` gives `undefined` |
| `getBooleanFromString` | it is the string `'true'` or `'false'`, in any letter case | `'TRUE'` gives `true`; `true` gives `undefined` |
| `getFloat` | it is a finite number (not `NaN`, not `Infinity`) | `12.34` gives `12.34`; `'12.34'` gives `undefined` |
| `getFloatFromString` | it is a string that starts with a number | `'12.34'` gives `12.34`; `12.34` gives `undefined` |
| `getInteger` | it is a finite number with no fraction | `1234` gives `1234`; `12.34` gives `undefined` |
| `getIntegerFromString` | it is a string whose leading number is a whole number | `'1234'` gives `1234`; `'12.34'` gives `undefined` |
| `getPositiveInteger` | it is an integer greater than zero | `1` gives `1`; `0` and `-1` give `undefined` |
| `getPositiveIntegerFromString` | it is a string whose leading number is a whole number greater than zero | `'1'` gives `1`; `'-1'` and `'0'` give `undefined` |
| `getObject` | it is a non-null object that is not an array | `{ foo: 'bar' }` gives the same object; `[]` and `null` give `undefined` |

### Limits to know about

- The `FromString` number functions read the start of the string, as `parseFloat` does, so trailing text is ignored: `getIntegerFromString('12abc')` is `12` and `getFloatFromString('12.34abc')` is `12.34`. If you need the whole string to be a number, check it yourself first.
- `getObject` accepts any non-array object, including `Date`, `Map` and class instances, and returns it unchanged. It does not look inside.
- Negative integers are valid for `getInteger` and `getIntegerFromString` (`-5` and `'-3'` pass).

## Contributing

The repository uses [Yarn 1](https://classic.yarnpkg.com), [Conventional Commits](https://www.conventionalcommits.org) (checked by commitlint) and Husky hooks:

```sh
yarn install --frozen-lockfile
yarn test      # Jest
yarn build     # writes dist/cjs, dist/esm, dist/umd and dist/types
```

Report bugs and questions in the [issue tracker](https://github.com/horatiuvlad/primitive-parser/issues).

## License

MIT. See [LICENSE](./LICENSE).
