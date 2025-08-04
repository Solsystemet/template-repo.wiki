# Branch Types
##Enviroment branches
### Prod
The code is ready to deploy, and SHOULD be bug free
### Dev
This is the primary development branch, where code changed rapidly, and is merged in from other branches

## Feature
This type of branch is used when adding a new feature.
### If merged to **Develop**.
- Naming: feat/{issueid}-{branch name}

### If merged to an **Epic**
- Naming: feat/{epic}/{issue id}-{branchname}

## Fix
This type of branch is used when fixing a feature, such as a bug or refactoring some code
### If merged to **Develop**.
- Naming: fix/{issueid}-{branch name}

### If merged to an **Epic**
- Naming: fix/{epic}/{issue id}-{branchname}

# Naming Conversion