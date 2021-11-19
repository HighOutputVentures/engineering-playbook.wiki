# Overview

## Epic
See more details of [Epic](https://github.com/HighOutputVentures/engineering-playbook/blob/main/agile-development/03-card-management/00_EPIC_CARD.md).

## Story
See more details of [Story](https://github.com/HighOutputVentures/engineering-playbook/blob/main/agile-development/03-card-management/01_STORY_CARD.md).

## Task 
See more details of [Task](https://github.com/HighOutputVentures/engineering-playbook/blob/main/agile-development/03-card-management/02_TASK_CARD.md).

## Bug
See more details of [Bug](https://github.com/HighOutputVentures/engineering-playbook/blob/main/agile-development/03-card-management/03_BUG_CARD.md).

## Hotfix
See more details of [Hotfix](https://github.com/HighOutputVentures/engineering-playbook/blob/main/agile-development/03-card-management/04_HOTFIX_CARD.md).

## Sub-task
See more details of [Sub-task](https://github.com/HighOutputVentures/engineering-playbook/blob/main/agile-development/03-card-management/05_SUB_TASK_CARD.md).

## Issue
See more details of [Issue](https://github.com/HighOutputVentures/engineering-playbook/blob/main/agile-development/03-card-management/06_ISSUE_CARD.md).

## Columns

## Swimlanes



## References
- https://www.notion.so/highoutput/Epic-c996f0c845d74fa1904cde7d285aa9de
- https://www.notion.so/highoutput/User-Story-88cefd0ac2834f6b966eb58f8d10a0da
- https://www.notion.so/highoutput/Acceptance-Criteria-a552f5f1d88a4813b9bbeef9a8bcc429
- 
# EPIC CARD
## What is an Epic?
Are large bodies of work that can be broken down into a number of smaller tasks (called stories).

## Why should we create an Epic?
To categorize and organize common pieces for the required work into a shippable pieces.

## When should I create an Epic?
When there are initiatives or a features that can be break into deliverable pieces.

## Difference between Epic and the other issue types?
Other card issue types describe a single piece of work, while epics on the other, are used to describe a group of issue relate to the same, larger body of work.

## Naming title guidelines
Make it shorter and easy to understand, you can initially name it like this.

### Examples
- Post
- Notifications
- Member Management 

> **NOTE**: However, there are some instances that you want to further narrow down the scope to fit on a release cycle

### Examples
- Bookmark Post
- View All Read Notifications
- Update Members

## Writing a description guidelines
An elavator ptich (value statement) that describes the epic in a clear and concise way

For  <customers>

Who <do something>

The <solution>

is a <something - the "how">

that <provides this value>

unlike <competitor, current solution, non-existing solution>

our solution <does something better -- the why?>

## Resources
1. [Scaled Agile Framework - Epic](https://www.scaledagileframework.com/epic/)
2. [Atlassian's Agile Tutorial - Epic](https://www.atlassian.com/agile/tutorials/epics)
3. [Atlassian's Project Management' Epics, Stories and Themes](https://www.atlassian.com/agile/project-management/epics-stories-themes)


# STORY CARD

## What is a Story / User Story?
A story is a behaviour or feature that a solution needs to implement in order to fulfill the needs of a user.

## Why should we create a Story?
1. It keeps focus on the user.
2. It enables collaboration.
3. It drives creative solutions.
4. It creates momentum.

## Naming title guidelines
Make the title _declarative_<sup>[1](https://github.com/HighOutputVentures/engineering-playbook/blob/main/agile-development/03-card-management/01_STORY_CARD.md#terms)</sup>.

For example:

Creator announces profile to Bitclout

## Writing a description guidelines
As as `<persona>`, I `<want to>`, `<so that>`.

For example:

```
As a Creator, I want to announce my newly created profile to Bitclout, so that they are aware I signed up on Jamclout.
```

###  Acceptance Criteria
Make use of `Gherkin`'s syntax by using `GIVEN`, `WHEN`, `THEN` and many more.

For example:

```gherkin
GIVEN the request have the status PENDING
WHEN the admin tries to approve it
THEN it should return an error
```

## Terms

1. It consists of a subject and a predicate, For example.
    
    My patient is having a hard time.
    
    The sky is blue.
    
    User is frustrated.

## Resources
1. https://www.atlassian.com/agile/project-management/user-stories
2. https://stratejos.ai/blog/naming-task-bug-user-story-titles/

# TASK CARD

## What is a Task?
It is a card, mostly used outside business flow.

## Naming title guidelines
Make the title _imperative_<sup>[1](https://github.com/HighOutputVentures/engineering-playbook/blob/main/agile-development/03-card-management/02_TASK_CARD.md#terms)</sup>.

For example:

Write a migration script for handling hashed value for field, `bankAccountNumber`.

## Writing a description guidelines
For example:

It should define the purpose and the additional details for this tasks.

## Terms
1. It expresses direct command, For example:
    Commit the message.

    Delete the row.

    Please join us for dinner.

## Resources
1. https://stratejos.ai/blog/naming-task-bug-user-story-titles/

# BUG CARD

## What is a Bug?
It is a problem that impairs a product or a service's functionality.

## Naming title guidelines
Naming the title for a bug card should help developers point out a specific problem.

We can format the bug card, like these:
1. `<persona / type of user>` `<contraction>` `<perform action>`
2. `<system feature> should <expected behavior> but doesn't`
3. `<persona / type of user> <gets result> but should <get different result>`

> **NOTE**: There are several ways to format the title of a Bug card. 
> 
> Please see [Naming Bug Cards](https://stratejos.ai/blog/naming-task-bug-user-story-titles/)

For example:

New user can't view homescreen

Member should not be able to see the other member's status.

## Writing a description guidelines
Add more details to guide the developer(s), like screen shots and narrowing down scenarios.

For example:

New user can't view homescreen when certain events

Add actual result and the expected result.

## Resources
1. https://stratejos.ai/blog/naming-task-bug-user-story-titles/

# HOTFIX CARD

## What is a Hotfix?
Unlike bug card, this card should be tested solely by developers who fixed this and bypasses the QA-related pipelines before release it to production.

## Naming title guidelines
For example:

New user can't view homescreen

> **NOTE**: There are several ways to format the title of a Hotfix card. 
> 
> Please see [Naming Bug Cards](https://stratejos.ai/blog/naming-task-bug-user-story-titles/)

## Writing a description guidelines
Add more details to guide the developer(s), like screen shots and narrowing down scenarios.

For example:

New user can't view homescreen when certain events

# SUB-TASK CARD

## What is a Sub-task?
This is to further break down Story Cards into fine-grained unit of work. This is also serve as a guide for developers.

## Naming title guidelines
Make the title _imperative_<sup>[1](https://github.com/HighOutputVentures/engineering-playbook/blob/main/agile-development/03-card-management/02_SUB_TASK_CARD.md#terms)</sup>.

For example:

Add an GraphQL endpoint to update a pending item

## Writing a description guidelines
It should define the purpose and the additional details for this tasks.

For example:

The item can be updated when the field, status, is PENDING.

The update would return an error message if the status is not PENDING.

## Terms
1. It expresses direct command, For example:
    Commit the message.

    Delete the row.

    Please join us for dinner.

## Resources
1. 1. https://stratejos.ai/blog/naming-task-bug-user-story-titles/

# ISSUE CARD

## What is an Issue?
This is a bug card under a specified story card. This can help us limit the scope of the incident

## Naming title guidelines
For example:

New user can't view homescreen

> **NOTE**: There are several ways to format the title of a Issue card. 
> 
> Please see [Naming Bug Cards](https://stratejos.ai/blog/naming-task-bug-user-story-titles/)

## Writing a description guidelines
Add more details to guide the developer(s), like screen shots and narrowing down scenarios.

For example:

New user can't view homescreen when certain events

## Resources
1. https://stratejos.ai/blog/naming-task-bug-user-story-titles/

# Columns

## To Do
These are priority cards moved from the Backlog and ready for development.

## In Progress
These are cards that are ongoing.

## In Review
These are cards that are development done but is getting a review from other collaborators.

## Ready For QA
These are cards ready to be tested.

## QA In Progress
These are the that is being testing. 

## QA Failed
These are the cards that failed on testing.

## Done
These are cards that passed the testing phase.


## Card Flow
_TODO_ Draw a diagram here

# Swimlanes