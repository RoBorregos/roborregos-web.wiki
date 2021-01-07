## Git repo standards
*Github Projects* will be used to organize issues.
The project will follow the Kanban board design, having these 5 main columns:
* Icebox: issues not delegated yet. 
* Backlog: issues already delegated. 
* In progress: issues we are currently working on. 
* Under review: issues with a PR already created to solve them and ready to be reviewed/currently being reviewed. 
* Done [can only be modified by the PM]: issues already accepted and merged. 

### Issues 
Specific objectives to perform, such as update the content in a view, fix responsiveness bug, create a view, etc.

To be able to move an issue from "In Progress" to "Under Review" you have to mark all checkboxes of the Merge Checklist in the issue.

### Pull Requests
To create a Pull Request you should follow this process:
1. Choose one of your issues
2. Branch from _develop_ with a specific name to the issue, **use camelcase**
3. Make your modifications in the corresponding files, git pull and push
4. Check that everything on the Merge Checklist is done
5. Make the PR of your branch to **Develop**

### Check your code

Before uploading any code to the repository, be sure to run the following checks:

1. **Pass the eslint checker.** This is done automatically if you've installed the vscode extension. However, to do a manual check, simply run:

```bash
$ yarn eslint src
```

2. **Pass the flow checker.** This could be done automatically if you've installed the vscode extension. However, it is good to do a manual check. For that, check that your files have the following comment on the first line:

```
// @flow
```

This comment tells flow to check the file. Finally, simply run:

```bash
$ yarn flow check src
```

Or instead of `src`, you can select the specific file. I.e. `src/App.js`

Alternatively, one can also run the `eslint-check` and `flow-check` scripts.


3. **Pass the tests** This ensures that nothing has been broken with your changes. To perform the check, run:

```bash
$ yarn test
```


### Branch standard
To create a branch use:

`git checkout –b [branch-name]`

The branch name depends on the purpose of the branch:
* **`feature/`**: Regular issues where something has to be developed (react component).
  * Ex: `feature/membersGrid`
* **`hotfix/`**: For small changes (typos, responsiveness arrangement, adding an image to the gallery, etc)
  * Ex: `hotfix/memberTitleTypo`
* **`content/`**: For changes in the content of the page (update of images/data)
  * Ex: `content/timeline`
* **`design/`**: For designers, issues to develop views
  * Ex: `design/candidatesPage`
* **`docs/`**: Docs or readme changes`

## Project Roles 
* PM
  * Checks PRs 
  * Defines issues and their priorities 
  * General support of anything about the project (testing,  
* Front-end/Content/Designer Developer
  * Solves issues in PRs

Note: If the PM wants to take a Developer Role she/he must choose one or two people to check their PRs. 

## Workflow 
### Sprints
Sprints can be done according to the PM's preference, but we recommend this structure:
1. Have a weekly meeting at the start of the week.
2. Putting a PR update limit to 24 hours before the weekly meeting, so that PM has time to review them and developers have time to correct/modify them.
3. Have two-week sprints.

### Meetings
In the meetings, each person has to give a quick update about their progress. Meetings can be also used to discuss:
* Doubts that cannot be explained by message/discussion in PRs are resolved
* New design/implementation ideas
* Issues and their distribution

### Workload
The workload depends on the urgency of the update; Usually, what we look for is 4 stars per sprint.