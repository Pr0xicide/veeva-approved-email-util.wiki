List of functions to lint Veeva approved email tokens.

## Email Fragments

Validates if an email fragment has been defined correctly or not.

Example:

```JS
const { CATEGORY_TYPES } = require('veeva-approved-email-util/lib/tokens/category')
const { lint } = require('veeva-approved-email-util/lib/linting/token/email-fragment')

const veevaToken = {
  type: CATEGORY_TYPES.EMAIL_FRAGMENT,
  line: 1,
  token: '{{insertEmailFragments[-1,3]}}',
}

console.log(lint(validFragmentTokenObj).getGrade())
// Result: 'ERROR'

console.log(lint(validFragmentTokenObj).getMessage())
// Result: '...'
```

## User Input

## Vault
