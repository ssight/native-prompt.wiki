# 1. `native-prompt` is now the default export.
Before, you had to use `require` native prompt by either destructuring the object, or specifiying `prompt` at the end, like this:
```js
const prompt = require('native-prompt').prompt
const { prompt } = require('native-prompt') // Destructuring
import { prompt } from 'native-prompt' // Typescript
```

You can now do this:
```js
const prompt = require('native-prompt') // CommonJS
import prompt from 'native-prompt' // Typescript
```
If you try to destructure the object with version 2.x or higher, you'll get an error.

# 2. `defaultText` has moved to the `options` object.
In version 1.x, `defaultText` would be the third, optional parameter. This has changed in version 2.x, with `defaultText` now having to be specified in `options`. For example,
```js
prompt("This is a title.", "What would you really like to see next?", "Nothing") // No longer works
prompt("This is a title.", "What would you really like to see next?", { defaultText: "Nothing" }) // The new way
```
This also allows other options to be added in the future, along with the new `mask` option.