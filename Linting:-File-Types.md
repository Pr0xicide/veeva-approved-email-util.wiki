List of functions to lint Veeva approved email HTML files.

Currently there are only 3 file types:

1. [email template](#email-template)
2. [email fragment](#email-fragment)
3. [template fragment](#template-fragment)

## Email Template

Since email template files support all Veeva tokens. This checks for any duplicate tokens that should not be appearing more than one in any email template HTML file.

```js
const { CATEGORY_TYPES } = require('veeva-approved-email-util/lib/tokens/category')
const { lint } = require('veeva-approved-email-util/lib/linting/file/email-template')

const veevaTokens = [
  {
    line: 1,
    category: CATEGORY_TYPES.EMAIL_FRAGMENT,
    token: '{{insertEmailFragments}}',
  },
  {
    line: 10,
    category: CATEGORY_TYPES.EMAIL_FRAGMENT,
    token: '{{insertEmailFragments[1,2]}}',
  },
  {
    line: 100,
    category: CATEGORY_TYPES.TEMPLATE_FRAGMENT,
    token: '{{emailTemplateFragment}}',
  },
  {
    line: 200,
    category: CATEGORY_TYPES.TEMPLATE_FRAGMENT,
    token: '{{emailTemplateFragment}}',
  },
]

const logs = lint(veevaTokens)
logs.forEach((log) => {
  console.log(log.getGrade())
  console.log(log.getMessage())
})
// Result:
// 'ERROR'
// '...'
// 'ERROR'
// '...'
```

## Email Fragment

```js
const { CATEGORY_TYPES } = require('veeva-approved-email-util/lib/tokens/category')
const { lint } = require('veeva-approved-email-util/lib/linting/file/email-fragment')

const veevaTokens = [
  {
    line: 1,
    category: CATEGORY_TYPES.USER_INPUT,
    token: '{{customText(1)}}',
  },
  {
    line: 1,
    category: CATEGORY_TYPES.CONSENT,
    token: '{{insertConsentLines}}',
  },
  {
    line: 1,
    category: CATEGORY_TYPES.SIGNATURE,
    token: '{{insertSignature}}',
  },
]

const logs = lint(veevaTokens)
logs.forEach((log) => {
  console.log(log.getGrade())
  console.log(log.getMessage())
})
// Result:
// 'ERROR'
// '...'
// 'ERROR'
// '...'
// 'ERROR'
// '...'
```

## Template Fragment

```js
const { CATEGORY_TYPES } = require('veeva-approved-email-util/lib/tokens/category')
const { lint } = require('veeva-approved-email-util/lib/linting/file/template-fragment')

const veevaTokens = [
  {
    line: 1,
    category: CATEGORY_TYPES.USER_INPUT,
    token: '{{customText(1)}}',
  },
  {
    line: 1,
    category: CATEGORY_TYPES.CONSENT,
    token: '{{insertConsentLines}}',
  },
  {
    line: 1,
    category: CATEGORY_TYPES.SIGNATURE,
    token: '{{insertSignature}}',
  },
]

const logs = lint(veevaTokens)
logs.forEach((log) => {
  console.log(log.getGrade())
  console.log(log.getMessage())
})
// Result:
// 'ERROR'
// '...'
// 'ERROR'
// '...'
// 'ERROR'
// '...'
```
