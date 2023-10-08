## Creating issues
When creating new issue, in order for it to be tracked by the organisation's workflow, has to be named correctly. (1) The convention is:
* `feat-org: <short description of the task>` for organisational issues ( reserved for architects ),
* `feat-fe: <short description of the task>` for front end issues,
* `feat-be: <short description of the task>` for back end issues,
* `feat-db: <short description of the task>` for database issues.


:warning: Keep in mind that issues not abiding by this form should not be tracked in the sprint or present in the project.


(3) Issue should be tagged with corresponding tags.
![adding-issue](https://github.com/LARP2023Z/LARPex_design/assets/72550341/dc0dc78c-8fd2-4757-8b26-2e07273699b8)
## Creating pull requests
When creating PR's related to an issue remember:
* (1) PR names should be in convention of issues, with the `feat-*` prefix,
* (2) Architects reserve the right of approving PRs, **no PR should be merged without an architects aproval**.
* (3) One of each team members should assign themselves to an issue,
* (4) `Projects` field should be empty, the linking of issues to PRs will be in `Linking PRs to issues`,


Branches should be compliant with these names:
   * `feature/be/<branch name>` for back end features
   * `feature/fe/<branch name>` for front end features
   * `feature/db/<branch name>` for database features and updates
   * `feature/org/<branch name>` for organisational changes or updates ( reserved for architects )
   * `feature/arch/<branch name>` for architectural changes or updates ( reserved for architects )
![adding_pull_req](https://github.com/LARP2023Z/LARPex_design/assets/72550341/ce18dd80-db4e-4c27-a0e4-ee5351a5f3d2)
## Linking PRs to issues
![linking-issue-closes-pr](https://github.com/LARP2023Z/LARPex_design/assets/72550341/593ac1a9-04aa-4b7d-b596-96af37cca55a)
All that needs to be done is to put in the description `Closes <issue id>` in the example this id is `#3`.
## Closing issues
**When merging PR**, the issue will **close** along with the PR. It then will automatically move to `Done` in the kanban [board](https://github.com/orgs/LARP2023Z/projects/1/views/2) of **project** inside **organisation**. If the issue **does not have a PR linked to it**, then it should be closed manually, that action should automatically move it in the board to `Done`.
![image](https://github.com/LARP2023Z/LARPex_design/assets/72550341/868abb13-f791-4d55-963d-b79ddbbd4a59)
## Adding new entries to the wiki
The only thing that should be done is to add related information to the same pages and add new pages if you believe that there is a need for it. Otherwise no moderation will be done.