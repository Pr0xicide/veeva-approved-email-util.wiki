List of functions for building/reading Veeva tokens.

## Retrieve

### getVeevaTokens

Retrieves an array of Veeva tokens located in the HTML source code enclosed in {{}} brackets. Use [fs.readFile](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html#fs_fs_readfile_file_options_callback) to obtain the source code of an HTML file as a string.

Important Notes:

- this function will **NOT** validate/lint the HTML source code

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

## Category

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
//     category: 'user input',
//   },
//   {
//     line: 5,
//     token: '{{accLname}}',
//     category: 'content',
//   }
// ]
```

### getTokenCategorySummary

Get a summary on the number of tokens per each category from the `determineTokenCategory` function.

Example:

```js
const { getTokenCategorySummary } = require('veeva-approved-email-util/lib/tokens/category')

const veevaTokens = [
  {
    line: 5,
    token: '{{customText[Hi|Hello|Dear]}}',
    category: 'user input',
  },
  {
    line: 5,
    token: '{{accFname}}',
    category: 'content',
  },
  {
    line: 5,
    token: '{{accLname}}',
    category: 'content',
  },  
]

const summary = getTokenCategorySummary(veevaTokens)
console.log(summary)

//  Result:
// {
//   'content': 2,
//   'consent': 0,
//   'functionality': 0,
//   'user input': 1,
//   'email fragment': 0,
//   'template fragment': 0,
//   'signature': 0,
//   'unsubscribe': 0,
//   'vault': 0,
//   'unknown': 0
// }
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
