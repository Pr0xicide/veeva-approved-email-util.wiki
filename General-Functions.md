## getVeevaTokens

Retrieves all Veeva tokens in the provided string parameter. Then returns an array of objects of all tokens found within the string parameter.

Can use [fs.readFile](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html#fs_fs_readfile_file_options_callback) to obtain the source code of an HTML file as a string.

Important Notes:

- this function will **NOT** validate if a token is valid or not
- function will return `false` if the parameter is not a string type

Example:

```js
const vaeUtil = require('veeva-approved-email-util')
const exampleSourceCode = '
<html>
  <head>...</head>
  <body>
  ...
  {{customText[Hi|Hello|Dear]}} {{accLname}},
  ...
  </body>
</html>
'

console.log(vaeUtil.getVeevaTokens(exampleSourceCode))
// Result: [
//   {
//     line: 5,
//     value: '{{customText[Hi|Hello|Dear]}}'
//   },
//   {
//     line: 5,
//     value: '{{accLname}}'
//   }
// ]

console.log(vaeUtil.getVeevaTokens(123))
// Result: false
```

## determineTokenType

Loops through the tokens from `getVeevaTokens` and determines the token type and inserts the type into the object.

Example:

```js
const vaeUtil = require('veeva-approved-email-util')
const exampleSourceCode = '
<html>
  <head>...</head>
  <body>
  ...
  {{customText[Hi|Hello|Dear]}} {{accLname}},
  ...
  </body>
</html>
'
const veevaTokens = vaeUtil.getVeevaTokens(exampleSourceCode)
vaeUtil.determineTokenType(veevaTokens)

console.log(veevaTokens)
// Result: [
//   {
//     line: 5,
//     value: '{{customText[Hi|Hello|Dear]}}',
//     type: 'user-input',
//   },
//   {
//     line: 5,
//     value: '{{accLname}}',
//     type: 'content',
//   }
// ]
```

## buildDropdownToken

Constructs a Veeva approved email dropdown/picklist token by providing an array of strings to append to the token.

Example:

```js
const vaeUtil = require('veeva-approved-email-util')
const options = ['Hi', 'Hello', 'Dear']

console.log(vaeUtil.buildDropdownToken(options))
// Result: '{{customText[Hi|Hello|Dear]}}'

console.log(vaeUtil.buildDropdownToken([]))
// Result: false
```

## getDropdownOptions

Essentially the **opposite of** `buildDropdownToken`. Retrieves an array of all dropdown/picklist options in a {{customText[]}} token.

Important Notes:

- function will return `false` if parameter is not a string type

Example:

```js
const vaeUtil = require('veeva-approved-email-util')
const tokenExample = '{{customText[Hi|Hello|Dear]}}'

console.log(vaeUtil.getDropdownOptions(tokenExample))
// Result: ['Hi','Hello','Dear']

console.log(vaeUtil.getDropdownOptions(123))
// Result: false
```