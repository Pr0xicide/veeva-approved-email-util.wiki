## Email Fragments

Searches for tokens that are not supported in email fragments. Returns an array of objects containing the tokens that are not supported in email fragments.

Example:

```JS
const {file: {emailFragment}} = require('veeva-approved-email-util').lint

const validCode = '{{accFname}} {{accLname}} {{PieceLink}}'
const invalidCode = '{{customText[1|2|3]}} {{customText}}'

console.log(emailFragment.isValid(validCode))
// Result: true

console.log(emailFragment.isValid(invalidCode))
// Result: 
// [
//   { line: 1, value: '{{customText[1|2|3]}}', type: 'user-input' },
//   { line: 1, value: '{{customText}}', type: 'user-input' }
//   ...
// ]
```

## Template Fragments

Searches for tokens that are not supported in template fragments. Returns an array of objects containing the tokens that are not supported in template fragments.

Example:

```JS
const {file: {templateFragment}} = require('veeva-approved-email-util').lint

const validCode = '{{accFname}} {{accLname}}'
const invalidCode = '{{customText[1|2|3]}} {{customText}}'

console.log(templateFragment.isValid(validCode))
// Result: true

console.log(templateFragment.isValid(invalidCode))
// Result: 
// [
//   { line: 1, value: '{{customText[1|2|3]}}', type: 'user-input' },
//   { line: 1, value: '{{customText}}', type: 'user-input' }
//   ...
// ]
```

## Additional Links

- [Approved Email Configuration Tokens](https://crmhelp.veeva.com/doc/Content/CRM_topics/Multichannel/ApprovedEmail/ManageCreateContent/CreatingContent/ConfigTokens.htm) - for full support on what tokens are supported in which document type
