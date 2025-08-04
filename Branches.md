This page describes how branches are used in this repository. Below is a diagram describing the workflow of merging and making pr from and to different branches:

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
Below is the different types of branches with descriptions and naming conventions. 

## Environment Branches
These are branches that are always active. All branches here should be bug free.

### Prod
The code is ready to deploy.

### Dev
This is the primary development branch, where code changed rapidly, and is merged in to other branches.

## Change Branches
Change branches is where the code changes before a PR is made. Each change branch type has a abbreviation. The naming convention for these branches are:

{change branch abbreviation}/{change branch id}-{change branch name}

### Feature
This type of branch is used when adding a new feature. 

_Abbreviation: feat_

### Fix
This type of branch is used when fixing a bug.

_Abbreviation: fix_

### Refactor
This type of branch is used when eliminating technical debt.

_Abbreviation: refac_

## Epic Branches
Epic branches is for when there are major changes or additions to the code base, where there may be a need for multiple developers to work on the same code. When working in a epic branch, change branches are made with the epic branch as the source.

### Naming Conventions
The format of the epic branch name is:

epic/{epic id}-{epic name}

For change branches with the epic as source the name is as follows:

{change branch abbreviation}/{epic id}-{epic name}/{change branch id}-{change branch name}
