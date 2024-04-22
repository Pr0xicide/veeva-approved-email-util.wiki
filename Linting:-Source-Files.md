## Email Fragments

Searches for tokens that are not supported in email fragments.

Example:

```JS
const {file: {emailFragment}} = require('veeva-approved-email-util')

const validCode = '{{accFname}} {{accLname}} {{PieceLink}}'
const invalidCode = '{{customText[1|2|3]}} {{customText}}'

console.log(emailFragment.isValid(validCode))
// Result: true

console.log(emailFragment.isValid(invalidCode))
// Result: 
// [
//   grade: 'ERROR',
//   message: '...'
// ]
```

## Template Fragments

```JS

```

## Additional Links
