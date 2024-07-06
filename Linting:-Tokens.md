List of functions to lint Veeva approved email tokens.

## Content

```JS
const { CATEGORY_TYPES } = require('veeva-approved-email-util/lib/tokens/category')
const { lint } = require('veeva-approved-email-util/lib/linting/token/content')

const validToken = {
  type: CATEGORY_TYPES.CONTENT,
  line: 1,
  token: '{{User.MobilePhone}}',
}
console.log(lint(validToken).getGrade())
// Result: 'PASS'

const invalidToken = {
  type: CATEGORY_TYPES.CONTENT,
  line: 1,
  token: '{{User.Nonexistant_Field}}',
}
console.log(lint(invalidToken).getGrade())
// Result: 'WARNING'
```

## Email Fragments

```JS
const { CATEGORY_TYPES } = require('veeva-approved-email-util/lib/tokens/category')
const { lint } = require('veeva-approved-email-util/lib/linting/token/email-fragment')

const validToken = {
  type: CATEGORY_TYPES.EMAIL_FRAGMENT,
  line: 1,
  token: '{{insertEmailFragments[1,3]}}',
}
console.log(lint(validToken).getGrade())
// Result: 'PASS'

const invalidToken = {
  type: CATEGORY_TYPES.EMAIL_FRAGMENT,
  line: 1,
  token: '{{insertEmailFragments[-1,3]}}',
}
console.log(lint(invalidToken).getGrade())
// Result: 'ERROR'
```

## User Input

```JS
const { CATEGORY_TYPES } = require('veeva-approved-email-util/lib/tokens/category')
const { lint } = require('veeva-approved-email-util/lib/linting/token/user-input')

const validToken = {
  type: CATEGORY_TYPES.USER_INPUT,
  line: 1,
  token: '{{customText[1|2|3]}}',
}
console.log(lint(validToken).getGrade())
// Result: 'PASS'

const invalidToken= {
  type: CATEGORY_TYPES.USER_INPUT,
  line: 1,
  token: '{{customText[<strong>1</strong>|<em>2</em>]}}',
}
console.log(lint(invalidToken).getGrade())
// Result: 'ERROR'
```

## Vault

```JS
const { CATEGORY_TYPES } = require('veeva-approved-email-util/lib/tokens/category')
const { lint } = require('veeva-approved-email-util/lib/linting/token/vault')

const validToken = {
  type: CATEGORY_TYPES.VAULT,
  line: 1,
  token: '{{$20]}}',
}
console.log(lint(validToken).getGrade())
// Result: 'PASS'

const invalidToken = {
  type: CATEGORY_TYPES.VAULT,
  line: 1,
  token: '{{$XXX-XXX-XXXXXX}}',
}
console.log(lint(invalidToken).getGrade())
// Result: 'ERROR'
```