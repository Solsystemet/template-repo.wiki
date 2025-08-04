This page describes how branches are used in this repocitory. Below is a diagram describing the workflow of merging and makeing pr from and to different branches:

```mermaid
graph LR;
   classDef a stroke-dasharray: 9,5,stroke-dashoffset: 900,animation: dash 25s linear infinite;
   
   subgraph Task Branches
      direction LR

      feat/001-auth-hook

      subgraph Calender Epic Branches
         direction LR
         fix/002-calender/003-event-handler fie@-- PR --> epic/002-calender
         epic/002-calender efi@--> fix/002-calender/003-event-handler
      end
   end
   
   feat/001-auth-hook fed@-- PR --> dev
   dev dfe@--> feat/001-auth-hook

   epic/002-calender ed@-- PR --> dev
   dev de@--> epic/002-calender
   
   subgraph Enviroment branches
      direction LR

      dev dp@-- PR --> prod;
   end

   class dp,fed,dfe,fie,efi,ed,de a
```

# Branch Types
## Enviroment branches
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