This document outlines our Agile practices and how we utilize GitHub for managing & tracking our work. This is the **internal (OneStop team members)** process for development. External contributors should read our [[contribution guidelines|Contribution-Guidelines]].

## Table of Contents
* [[Sprints|Internal-Development-Practices#sprints]]
* [[Sprint Planning|Internal-Development-Practices#sprint-planning]]
* [[Backlog Refining|Internal-Development-Practices#backlog-refining]]
* [[Epics, User Stories, and Bugs|Internal-Development-Practices#epics-user-stories-and-bugs]]
* [[Versioning|Internal-Development-Practices#versioning]]
* [[Git Workflow|Internal-Development-Practices#git-workflow]]
* [[Teammate of the Month|Internal-Development-Practices#teammate-of-the-month]]


## Sprints
The work-in-progress is always depicted via the issues and pull requests found on our [current sprint board][sprint board]. 

Issues in the TODO column are in priority order and worked on from the top down. In order to track the work done, all commits must be linked to their corresponding issues in one of two ways:
  * Referencing the issue number (n) in your commit message with `#n`
  * With a comment on the commit message (through GitHub) with the issue number appended

Completed work is moved into the Ready For Review column, where another team member will review the associated commits and, if found acceptable, move the issue to Done and close it. All team members should participate in reviewing work and strive to keep the number of issues in the Ready For Review column below 10. 

Work represented in the Done column is discussed in sprint reviews and the column is emptied at the start of the next sprint.



## Sprint Planning
Helpful links:
* [Current Sprint board][sprint board]
* [Open bugs](https://github.com/cires-ncei/onestop/issues?utf8=%E2%9C%93&q=is%3Aopen%20label%3Abug%20no%3Aproject)
* [Issues that are not associated with an epic and are not bugs](https://github.com/cires-ncei/onestop/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20no%3Aproject%20-label%3Abug%20-label%3Afuture-feature)
* [Epics board][epics board]

Prior to beginning a sprint, the team holds a sprint planning meeting with the following steps to ensure we are working on the highest-priority issues. Except for absolutely critical, world-ending issues that may pop up during the course of our sprint, we agree as a team to stay focused on the work we define for ourselves at sprint planning.

#### #1: Cleanup Sprint Board
In the first step of the meeting we make sure all stories in the Done column of our current sprint board are closed before clearing out the column. After this, we verify stories in Ready For Review have been reviewed (then close them & remove from the board) or still need to be reviewed.

#### #2: Check Open Bugs
So that we make sure not to forget any bugs that have been reported, before adding any other work to our upcoming sprint we will review all open bugs (see link at top of section). If any are critical, add them to the OneStop Current Sprint project. This is also a good opportunity to review if any bugs have actually been resolved via work in other issues or if they are no longer relevant. In such cases, we can note where the bug was resolved/deemed no longer a concern and close the issue.

#### #3: Check Open Non-Bug/Non-Epic-Specific Issues
In the event any smaller tasks have come in to our backlog that are neither bugs nor associated with an epic, we will review them during sprint planning. As is the case with bugs, anything deemed critical should be pulled into the upcoming sprint by adding it to the current sprint project. A link has been provided above with the correct filters pre-applied.

#### #4: Review Pending Stories For Current Epics
Looking at the epics board, we will pull in defined work from the two open epics to the current sprint that the team agrees we have the bandwidth to support. This is NOT where we define specific tasks to be worked for an epic; that is done during [[backlog refining|Internal-Development-Practices#backlog-refining]]. Work pulled into the upcoming sprint should already be clearly defined and ready to be worked on.

#### #5: Add & Prioritize Cards From Triage to Current Sprint TODO
Returning to the OneStop Current Sprint board, we now add cards from `+ Add cards (# new)` at the top right of the project. The ones we've added from steps 2 through 4 will be waiting under Triage. These cards should be placed in priority order (top down) in the TODO column.




## Backlog Refining
Helpful links:
* [Open bugs](https://github.com/cires-ncei/onestop/issues?utf8=%E2%9C%93&q=is%3Aopen%20label%3Abug%20no%3Aproject)
* [Issues that are not associated with an epic and are not bugs](https://github.com/cires-ncei/onestop/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20no%3Aproject%20-label%3Abug%20-label%3Afuture-feature)
* [Future feature issues](https://github.com/cires-ncei/onestop/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20no%3Aproject%20label%3Afuture-feature%20)
* [Epics board][epics board]

Halfway through our sprints, the team holds a backlog refining meeting to flesh out user stories, brainstorm some of the work we expect to be a part of our epics-in-progress, and quickly review any open bugs/non-epic-specific issues. These steps are here to help us ensure we have enough clearly defined work before starting the next sprint.

#### #1: Check Open Bugs
This is our opportunity to address whether we need to work on any critical bugs before our regularly scheduled sprint work is addressed. Likewise, we can double check open bugs have not already been resolved or become inapplicable.

#### #2: Check Open Non-Bug/Non-Epic-Specific Issues
As is covered in [[sprint planning|Internal-Development-Practices#3-check-open-non-bugnon-epic-specific-issues]], this is another chance to see if any critical work has come up that we need to prioritize over the planned sprint tasks.

#### #3: Check Future Feature Issues
...Just in case someone got overzealous at some point and opened an issue related to a backlogged epic. Said epic might be next up!

#### #4: Review Epic Board
This is our time to add some details to epics in progress as a team, whether this is half-baked notes or fleshing out an actual issue to be pulled into the next sprint at our sprint planning meeting.



## Epics, User Stories, and Bugs
The OneStop team uses two GitHub boards to keep track of work -- [current sprint][sprint board] and [epics][epics board]. User stories and bugs are tracked as issues, and epics consist of multiple issues that together comprise a new feature or large chunk of work.

The team works together to loosely define and prioritize epics on the board. We aim to work on no more than two epics at a time, which have their own columns on the epics board with associated work represented as either issues or notes (to be defined into clear work eventually). If any issues are created that are associated with an epic that is low priority at the time, it should be tagged with the `future-feature` label.

In the event a bug is spotted, we use the `bug` label to identify the issue as such.

Sometimes there may be work that is not a bug or related to any epics -- these issues are reviewed and pulled into sprints where appropriate and do not need any special labels.



## Versioning
The OneStop project uses [semantic versioning](http://semver.org/) to number release versions. Semantic version numbers take the form `major.minor.patch`, where:
* Bug fixes increment the `patch` number (e.g. `1.0.0` to `1.0.1`)
* New features increment the `minor` number and reset `patch` (e.g. `1.0.1` to `1.1.0`)
* Changes to the public API/breaking changes increment the `major` version and reset `minor` and `patch` (e.g. `1.1.2` to `2.0.0`)



## Git Workflow
We have two main branches that are never deleted:
  * `master` always points to the latest release
  * `develop` contains changes being prepped for a release

Other branches in the project reflect either official releases or features in progress.

### Releases: Tags and Release Branches
When it's time for the creation of a new release, the code is merged onto both `master` and a new major release branch, if applicable (`major.x.x`). Follow these steps to publish a release:

  1. Branch off `develop` and use the branch name format `release/{version}`,
     e.g.

      ```sh
      git fetch origin
      git checkout -b release/1.0.0 origin/develop
      ```

  1. Update the following version locations:
     * Client: version updated in `package.json` file
     * Base project: version updated in the top-level `build.gradle` file

  1. Open a [pull request] from your `release/` branch to merge into `master`.
     List the key changes for a release in the pull request description. (The
     diff will show you exactly what has changed since the previous release.)

  1. Tag the release on the `master` branch **or** create the tag when you
     draft the release notes.

  1. Write the release notes on GitHub: 
     * [Draft the release][draft release] from the corresponding tag on the
       `master` branch.
     * Have at least one team member review the release notes.
     * Publish the [release](https://github.com/cires-ncei/onestop/releases)
       on GitHub.

  1. If this is a major release, leave the new release branch in existence. Otherwise, merge the new release 
     branch into the existing major release branch and delete the new release branch.
     * E.g., *release/3.0.0* stays as `release/3.x` whereas *release/3.1.2* is merged into `release/3.x` then deleted.

### Active Development
Development on future releases exists on the `develop` branch until it is ready for release. 


#### Bug Fixes
Once a release branch has been created, new commits to it are strictly bug fixes. These may be pushed back to `develop` if the bug exists in the next release code as well. 

Bug fixes are *only* applied to the most recent release branch; once a new release exists, prior releases are considered deprecated and known bugs will not be resolved in earlier release branches.

#### New Features
We introduce new features and major changes with the following steps:
  1. Make a new branch off `develop`. As a naming convention, your branch name can be anything except `master`,
       `develop`, or with the `release/` or `hotfix/` prefix:

      ```sh
      git fetch origin
      git checkout -b feature/foo origin/develop
      ```

  1. Write code, write [[tests|Testing-Guidelines]]!  
   ![Hard at work](https://media.giphy.com/media/11JTxkrmq4bGE0/giphy.gif)

  1. [Create a pull request](https://github.com/cires-ncei/onestop/compare) once development is complete and 
    request a review.

  1. Reviewer merges changes back into the `develop` branch and deletes working branch.



## Teammate of the Month
![Skeletor](http://i.imgur.com/gK3odqF.jpg)


[draft release]: https://github.com/cires-ncei/onestop/releases/new
[git tag]: https://git-scm.com/book/en/v2/Git-Basics-Tagging
[new release]: https://github.com/cires-ncei/onestop/releases/new
[pull request]: https://github.com/cires-ncei/onestop/compare
[releases]: https://github.com/cires-ncei/onestop/releases
[semver]: http://semver.org/
[jfrog]: https://oss.jfrog.org/artifactory/webapp/#/home
[github issues]: https://github.com/cires-ncei/onestop/issues/new
[sprint board]: https://github.com/cires-ncei/onestop/projects/1
[epics board]: https://github.com/cires-ncei/onestop/projects/4