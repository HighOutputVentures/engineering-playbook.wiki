# Overview
Reviewing  of PRs

## Goals
- Improve code quality
- Grow by learning
- Develop shared understanding

# Pull Request
Changes should go througl Pull Request (PR) for code review.

### Templates
```markdown
## Description

Add description

## References

- [JIRA card](https://identifi.atlassian.net/browse/JAM-1)

## Platform

- [ ] Backend
- [ ] Web
- [ ] Mobile
- [ ] DevOps
- [ ] QA Automation

## Types of changes

- [ ] Bug fix
- [ ] Non-breaking change
- [ ] Breaking change

## Affected Components

- [ ] Admin
- [ ] API
- [ ] Integration
- [ ] CI/CD
- [ ] Terraform
- [ ] Packer
- [ ] Others

```

# Author's Checklist
## Describe your PR
- Give the PR a descriptive title, so that other members can easily (in one short sentence) understand what a PR is about
- Every PR should have a proper, that shows the reviewer what has been changed and why.


## Inclusion for reviewers
- Adding someone less familiar with the project or the language can aid in verifying the changes are understandable, easy to read, and increases the expertise within the team.
- It is important to include reviewers from both organizations for knowledge transfer.


## Open to receive feedback
- Resolve a comment, if the requested change has been made.
- Mark the comment as "won't fix", if you are not going to make the requested changes and provide a clear reasoning
  - If the requested change is within scope of the task, "I'll do it later" is not an acceptable reason!
  - If the requested change is out of scope, create a new work item (task or bug) for it.
- If you don't understand a comment, ask questions in the review itself as opposed to a private chat
- If a thread gets bloated without a conclusion, have a meeting with the reviewer (call them!)


## Track progress
If the reviewers have not responded in a reasonable time (a day or two), ping them or raise the issue in a daily meeting.

# Reviewer's Checklist

- The correctness of the business logic embodied in the code.
- The correctness of any new or changed tests.
- The readability and maintenance of the overall design decisions reflected in the code.
- The checklist of common errors that the team maintains.
  
## General Guidance

### Understand the code you are reviewing
- Read every line changed.
- Read the code in some logical sequence to aid understanding.
- If you don't fully understand a change in a file because you don't have context, click to view the whole file and read through the surrounding code or checkout the changes and view then in text editor or IDE.
- Ask the author to clarify.

### Be considerate
- Be positive -- encouraging appreciation for good practices.
- Use "we" instead of "you". Code reviews are not personal and language matters.
- Prefer asking questions above statements. There might be a good reason for the author to do something.
- If you make a direct comment, explain why the code needs to be changed, preferably with an example.
- If a few back-and-forth comments don't resolve a disagreement, have a quick talk with each other (call). Don't forget to update the PR with what you agreed on and why.

### Make comments clear
- Explain why the code needs to change.
- Suggest changes to a PR by using the suggestion feature
- If one or two comments don't resolve a disagreement, create a group discussion or threads.

### Decide on a common standard for each language
- Automate as much as possible (styling, etc.) to avoid the for `"Nit's"` and allow the reviewer to focus more on functional aspects of the PR.

## First Pass
### Pull Request Overview
- Does the PR description make sense?
- Do all the changes logically fit in this PR, or are there unrelated changes?
- If necessary, are the changes made reflected in updates to the README or other docs? Especially if the changes affect how the build the user code.

### User Facing Changes
- If the code involves a user-facing change, is there an image that explains the functionality? If not, it might be key to validate the PR to ensure the change does what is expected.
- Ensure UI changes look good without unexpected behavior.


### Design
- Do the interactions of the various pieces of code in the PR make sense?
- Does the code recognize and incorporate architectures and coding patterns?

## Code Quality Pass

### Complexity
- Are functions too complex?
- Is the single responsibility principle followed? Functions or class should do one 'thing'.
- Should a function be broken into multiple functions?
- If a function/method has greater than 3 arguments, it is potentially overly complex.
- Does the code add functionality that isn't needed?
- Can the code be understood easily by code readers?

### Naming/readability
- Did the developer pick good names for functions, variables, and etc.?
  
### Error Handling
- Are errors handled gracefully and explicitly when necessary?


### Functionality
- possible cause of race conditions.
- could the code be optimized?
- does the functionality fit in the bigger picture? Can it have negative effects to the overall system?
- Security flaws
- does the variable name reveal any customer specific information?
- Are we logging the customer's sensitive information?

### Style
- Are there extraneous comments? If the code isn't clear enough to explain itself, then the code should be made simpler. Comments may be there to explain why some code exists.
- Does the code adhere to the style guide/conventions that have agreed upon? We use automated styling like, `Pretter`.
- 
### Tests
- Tests should always be committed in the same PR as the code itself (‘I’ll add tests next’ is not acceptable).
- Make sure tests are sensible and valid assumptions are made
- Make sure edge cases are handled as well.
- Tests can be great source to understand the changes. It can be a strategy to look at tests first to help you understand the changes better.
# Typescript Checklist
- [ ] Does the code follow the code standards
- [ ] Are tests arranged correctly with the Arrange/Act/Assert pattern and properly documented in this way?
- [ ] Are unit tests used where possible?


## Eslint
```json
{
  "parser": "@typescript-eslint/parser",
  "plugins": ["@typescript-eslint", "import"],
  "extends": [
    "airbnb-base",
    "plugin:@typescript-eslint/recommended",
    "plugin:import/typescript"
  ],
  "settings": {
    "import/resolver": {
      "typescript": {}
    }
  },
  "env": {
    "node": true,
    "mocha": true
  },
  "rules": {
    "max-len": ["error", 128],
    "import/extensions": "off",
    "func-names": "off",
    "semi": "off",
    "no-shadow": "off",
    "@typescript-eslint/no-shadow": ["error"],
    "import/no-extraneous-dependencies": "off",
    "@typescript-eslint/semi": ["error"],
    "@typescript-eslint/explicit-module-boundary-types": "off",
    "import/prefer-default-export": "off",
    "@typescript-eslint/ban-types": "off",
    "class-methods-use-this": "off",
    "object-curly-spacing": "off",
    "@typescript-eslint/object-curly-spacing": ["error", "always"],
  }

}

```

## Setting up Prettier
```json
{
  "singleQuote": true,
  "trailingComma": "all",
  "tabWidth": 2,
  "semi": true
}
```

## Pre-commit hooks
We're using [`husky`](https://github.com/typicode/husky)

```sh
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# your command here
```

## Auto formatting with VS Code
```json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
}
```

# Slack Bot Integration
There are bot to help signal for code reviews.

Please see, [HOV DevOps Bot](https://github.com/HighOutputVentures/hov-devops-bot)

# Recipes

## Gherkin

### One Scenario should only have one result

```gherkin
Scenario: Simple product search
    Given the shoe store home page is displayed
    When the search phrase "red pumps" is entered
    Then results for "red pumps" are shown
    When the user searches for images from the results page
    Then image results for "red pumps" are shown
```
It has two result since, it has two `When-Then`.

Separating `When-Then` into two scenarios would create on result for each scenario.

```gherkin
Scenario: Simple Web search
    Given the shoe store home page is displayed
    When the search phrase "red pumps" is entered
    Then results for "red pumps" are shown

Scenario: Simple Web image search
    Given shoe store search results for "red pumps" are displayed
    When the user searches for images from the results page
    Then image results for "red pumps" are shown
```

This is easy to trace because each failure points to a unique problem.

It is concise and more focus on a particular scenario.

> **💡 Advisory Note:**
>
> ### The Cardinal Rule of BDD: One Scenario, One Behavior!
> 
> `1 behavior -> 1 example -> 1 scenario -> 1 test -> 1 result`

### Deliver it in declarative form that enough to have a descriptive steps
```gherkin
Scenario: Shoes
  Given I want shoes
  When I buy shoes
  Then I get them
```

This is a declarative form, BUT too vague and ambiguous.

```gherkin
Scenario: Purchase shoes through the app
  Given my username is "jessica8494"
  And my password is "PleaseDontPutSecretsInGherkin"
  When I navigate the browser to "www.shoestore.com"
  And I enter my username into the "Username" field
  And I enter my password into the "Password" field
  And I click the login button
  And I wait "10" seconds
  Then the Shoe Store home page is displayed
  And the title banner contains the text "Shoe Store"
  And the shopping cart is empty
  When I click the search bar
  And I type "red pumps" into the search bar
  And I click the search button
  And I wait "30" seconds
  Then the search results page is displayed
  And the search results page shows "10" results per page
  And ...
```

Now take this another example, a complete opposite of the previous one. This is written in an imperative form and it is too descriptive.

```gherkin
Scenario: Add shoes to the shopping cart
  Given the shoe store home page is displayed
  When the shopper searches for "red pumps"
  And the shopper adds the first result to the cart
  Then the cart has one pair of "red pumps"
```

### Make use of datatable to display unique examples

```gherkin
Scenario outline: Invalid Password
  GIVEN the password contain <invalid-format>
  WHEN the user navigate to another field
  THEN it would notify an error

   | invalid-format |
   | -------------- |
   | test           |
   | 123            |
   | teeest123      |
   | qwetest123     |
```

### Make use of third person and be consistent throughout the scenario
```gherkin
Scenario: Guests only see the promos
  Given the guest is unregistered.   
  When the guests applies to a promo
  Then he sees an error pop up message
```


### Remove ambiguity
```gherkin
And image links for "sneakers"
And video links for "sneakers"
```

Clarify it like this:
```gherkin
And the results page shows image links for "sneakers"
And the results page shows video links for "sneakers"
```

### Make it consistent
- `Given` steps **should use past or present-perfect tense**, because they represent an initial state that must already be established.
- `When` steps **should use present tense**, because they represent actions actively performed as part of the behavior.
- `Then` steps **should use present or future tense**, because they represent what should happen after the behavior actions.

### Each `Scenario` should be independent

It could run alone and should not rely to other scenarios in order to run correctly.

## Resources
1. [High Output Engineering -- Code Review](https://www.notion.so/highoutput/Code-Review-80d4445e3527418a96e922bab557bd4b)
2. [Better Behavior Driven Development -- 4 Rules Writing Good Gherkin](https://techbeacon.com/app-dev-testing/better-behavior-driven-development-4-rules-writing-good-gherkin)
3. [Are Gherkin Scenario with Multiple When-Then Pairs Okay](https://automationpanda.com/2018/02/03/are-gherkin-scenarios-with-multiple-when-then-pairs-okay/)
4. [Should gherkin steps use first-person or third-person?](https://automationpanda.com/2017/01/18/should-gherkin-steps-use-first-person-or-third-person/)
5. [BDD -- Collaboration without automation](https://automationpanda.com/2017/07/26/bdd%e2%80%91%e2%80%91-collaboration-without-automation/)
6. [BDD -- Automation without Collaboration](https://automationpanda.com/2017/07/26/bdd-automation-without-collaboration/)
7. [BDD Example Mapping](https://automationpanda.com/2018/02/27/bdd-example-mapping/)