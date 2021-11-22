# Source Control

# Branch Policies
Configure protected branches at Git

## Naming Branches
`feature/*`
`fix/*`


## Merge Strategies
Squash and Merge

### Advantage of `Squash and Merge`

Follow the code standards


Peer code reviews

## Branching Model
 
Git Flow

Trunk-Based

## Commit Message
Follow this format:
```sh
type(scope): concise imperative message

message body

footer
```

For example,
```
feat(api): add basic member's CRUD API
```

## Versioning
semver

major.minor.patch.[rc]-[N]