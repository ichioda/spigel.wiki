# Requirements
* **Node.js 10.0.0+**

A firm grasp of **ES6 + async/await** syntax is recommended.

To assure the fast processing of images, the library depends on [Sharp](https://github.com/lovell/).

# Usage
```bash
npm install tamayo
```

## Example

Typescript:
```ts
import { compare } from  'tamayo';

async function someFunction() {
const result = await compare('./example.png', './example2.png', { humanize: true });
// => { distance: 'different', hash: { hashA: '...', hashB: '...' } }
}
```

JavaScript:
```js
const { compare } = require('tamayo');

async function someFunction() {
const result = await compare('./example.png', './example2.png', { humanize: true });
// => { distance: 'different', hash: { hashA: '...', hashB: '...' } }
}
```
