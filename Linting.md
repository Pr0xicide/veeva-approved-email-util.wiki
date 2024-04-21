Still a **WORK IN PROGRESS**.

Part of the library which contains functions that act as a linter for the source code of approved emails.

## Token: Email Fragment

Validates if an email fragment has been defined correctly or not.

Example:

```JS
const {lint: {token}} = require('./veeva-email-util')
const fragmentObj = {
  line: 1
  type: token.type.EMAIL_FRAGMENT
  value: '{{insertEmailFragments[-1,3]}}'
}

console.log(token.emailFragment.isValid(validFragmentTokenObj))
// Result: 
// {
//   grade: 'ERROR',
//   message: '...'
// }
```

## Token: User Input

Validates if user input tokens are defined correctly or not.

Example:

```JS
const {lint: {token}} = require('./veeva-email-util')
const inputTokenObj = {
  line: 1
  type: token.type.USER_INPUT
  value: '{{customText[1|{{customText[1.1|1.2|1.3]}}|2]}}'
}

console.log(token.input.isValid(inputTokenObj))
// Result: 
// {
//   grade: 'CRITICAL',
//   message: '...'
// }
```