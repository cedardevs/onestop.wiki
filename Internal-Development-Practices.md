This is the internal (OneStop team members) process for development. External contributors should read our [[contribution guidelines|Contribution-Guidelines]].
===


## Sprints
The work-in-progress is always depicted via the issues and pull requests found on our [current sprint board](https://github.com/cires-ncei/onestop/projects/1). 

Issues in the TODO column are in priority order and worked on from the top down. In order to track the work done, all commits must be linked to their corresponding issues in one of two ways:
  * Referencing the issue number (n) in your commit message with `#n`
  * With a comment on the commit message (through GitHub) with the issue number appended

Completed work is moved into the Ready For Review column, where another team member will review the associated commits and, if found acceptable, move the issue to Done and close it. All team members should participate in reviewing work and strive to keep the number of issues in the Ready For Review column below 10. 

Work represented in the Done column is discussed in sprint reviews and the column is emptied at the start of the next sprint.


## Epics and User Stories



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



[draft release]: https://github.com/cires-ncei/onestop/releases/new
[git tag]: https://git-scm.com/book/en/v2/Git-Basics-Tagging
[new release]: https://github.com/cires-ncei/onestop/releases/new
[pull request]: https://github.com/cires-ncei/onestop/compare
[releases]: https://github.com/cires-ncei/onestop/releases
[semver]: http://semver.org/
[jfrog]: https://oss.jfrog.org/artifactory/webapp/#/home
[github issues]: https://github.com/cires-ncei/onestop/issues/new