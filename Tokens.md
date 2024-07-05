List of functions for building/reading Veeva tokens.

## Retrieve

### getVeevaTokens

Retrieves all Veeva tokens in the provided string parameter. Then returns an array of objects of all tokens found within the string parameter.

Can use [fs.readFile](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html#fs_fs_readfile_file_options_callback) to obtain the source code of an HTML file as a string.

Important Notes:

- this function will **NOT** validate/lint if a token is valid or not
- function will return `false` if the parameter is not a String type
- Veeva tokens are determined by anything inside of double curly brackets `{{}}`

Example:

```js
const { getVeevaTokens } = require('veeva-approved-email-util/lib/tokens/retrieve')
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

console.log(getVeevaTokens(exampleSourceCode))
// Result: [
//   {
//     line: 5,
//     token: '{{customText[Hi|Hello|Dear]}}'
//   },
//   {
//     line: 5,
//     token: '{{accLname}}'
//   }
// ]

console.log(getVeevaTokens(123))
// Result: false
```

## Token Category

### determineTokenCategory

Loops through the tokens returned from the `getVeevaTokens` function and determines the token category and inserts the category in the array.

Example:

```js
const { getVeevaTokens } = require('veeva-approved-email-util/lib/tokens/retrieve')
const { determineTokenCategory } = require('veeva-approved-email-util/lib/tokens/category')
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
const veevaTokens = getVeevaTokens(exampleSourceCode)
determineTokenCategory(veevaTokens)

console.log(veevaTokens)
// Result: [
//   {
//     line: 5,
//     token: '{{customText[Hi|Hello|Dear]}}',
//     type: 'user input',
//   },
//   {
//     line: 5,
//     token: '{{accLname}}',
//     type: 'content',
//   }
// ]
```

## Dropdowns

### buildDropdownToken

Constructs a Veeva approved email dropdown/picklist token by providing an array of strings.

Example:

```js
const { buildDropdownToken } = require('veeva-approved-email-util/lib/tokens/dropdowns')
const options = ['Hi', 'Hello', 'Dear']

console.log(buildDropdownToken(options))
// Result: '{{customText[Hi|Hello|Dear]}}'

console.log(buildDropdownToken([]))
// Result: false
```

### getDropdownOptions

Essentially the **opposite of** `buildDropdownToken`. Retrieves an array of all dropdown/picklist options from a dropdown/picklist token string.

Important Notes:

- function will return `false` if parameter is not a string type
- this function `not` validate/lint the dropdown options found

Example:

```js
const { getDropdownOptions } = require('veeva-approved-email-util/lib/tokens/dropdowns')
const tokenExample = '{{customText[Hi|Hello|Dear]}}'

console.log(getDropdownOptions(tokenExample))
// Result: ['Hi','Hello','Dear']

console.log(getDropdownOptions(123))
// Result: false
```
