# Standard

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

### Deliver it in declarative form,  enough to have descriptive steps

```gherkin
Scenario: Shoes
  Given I want shoes
  When I buy shoes
  Then I get them
```

This is a declarative form, BUT **too vague and ambiguous**.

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

Now take this another example, a complete opposite of the previous one. This is written in an imperative form and **it is too descriptive**.

```gherkin
Scenario: Add shoes to the shopping cart
  Given the shoe store home page is displayed
  When the shopper searches for "red pumps"
  And the shopper adds the first result to the cart
  Then the cart has one pair of "red pumps"
```

This example, have the right balance **to be declarative and at the same time have clear steps**.

### Make use of datatable to display unique examples

```gherkin
Scenario outline: Invalid Password
  GIVEN the password contain <invalid-format>
  WHEN the user navigates to another field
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

This example, have a clear persona.


### Remove ambiguity
```gherkin
And image links for "sneakers"
And video links for "sneakers"
```

Have ambigious steps, clarify it like this:

```gherkin
And the results page shows image links for "sneakers"
And the results page shows video links for "sneakers"
```

### Make it consistent

Take note of this steps and it's intention.

- `Given` steps **should use past or present-perfect tense**, because they represent an initial state that must already be established.
- `When` steps **should use present tense**, because they represent actions actively performed as part of the behavior.
- `Then` steps **should use present or future tense**, because they represent what should happen after the behavior actions.

## Resources
1. [Better Behavior Driven Development -- 4 Rules Writing Good Gherkin](https://techbeacon.com/app-dev-testing/better-behavior-driven-development-4-rules-writing-good-gherkin)
2. [Are Gherkin Scenario with Multiple When-Then Pairs Okay](https://automationpanda.com/2018/02/03/are-gherkin-scenarios-with-multiple-when-then-pairs-okay/)
3. [Should gherkin steps use first-person or third-person?](https://automationpanda.com/2017/01/18/should-gherkin-steps-use-first-person-or-third-person/)
4. [BDD -- Collaboration without automation](https://automationpanda.com/2017/07/26/bdd%e2%80%91%e2%80%91-collaboration-without-automation/)
5. [BDD -- Automation without Collaboration](https://automationpanda.com/2017/07/26/bdd-automation-without-collaboration/)
6. [BDD Example Mapping](https://automationpanda.com/2018/02/27/bdd-example-mapping/)
7. [What is a good feature or user story template](https://www.aha.io/roadmapping/guide/requirements-management/what-is-a-good-feature-or-user-story-template)