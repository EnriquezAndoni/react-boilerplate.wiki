## Table of contents

* [Introduction.](#introduction)
* [Start using Git Flow.](#start-using-git-flow)
* [Branch management.](#branch-management)
* [Creating a new task.](#creating-a-new-task)
    * [- 1. Prepare local repository.](#-1-prepare-local-repository)
    * [- 2. Create your feature.](#-2-create-your-feature)
    * [- 3. Commit your changes.](#-3-commit-your-changes)
    * [- 4. Finishing the feature.](#-4-finishing-the-feature)
* [More information.](#more-information)

## Introduction

react-boilerplate project uses Git Flow to manage branches, features and releases. Git Flow is a set of commands that encapsulates some Git commands in one. It makes easy to use the best practices on projects using Git. So, taking this into account, we are going to start using Git Flow.

## Start using Git Flow

First, we have to initialize Git Flow in our local repository starting in `master` branch. Open Git bash on the local repository and type the next commands.

```bash
$ git checkout master
$ git flow init
```

You will see a prompt asking for configurations, **enter the next values**:

```bash
$ git flow init

Which branch should be used for bringing forth production releases?
   - develop
   - master
Branch name for production releases: [master]

Which branch should be used for integration of the "next release"?
   - develop
Branch name for "next release" development: [develop]

How to name your supporting branch prefixes?
Feature branches? [feature/]
Bugfix branches? [bugfix/]
Release branches? [release/]
Hotfix branches? [hotfix/]
Support branches? [support/]
Version tag prefix? []
Hooks and filters directory? [...] 
```

Take into account that you should **use the suggested value in brackets entering only but an 'enter'**.

NOTE: Don't forget changing again to `develop` branch using the next command.

```bash
$ git checkout develop
```

## Branch management

We are going to use the next branches in the project.

1. `develop` to commit the **developments** of the project.
2. `master` to commit the **stable versions** of the project.
3. `release` to commit **releases** of the project.
4. `feature/*` to commit **tasks** related to the project. This task **must be merged** to `develop` branch.

## Creating a new task

Open Git bash in the local repository of the project. As explained before, we are going to use `feature` branches to create and develop tasks and we are going to merge them when finished. This whole process will be done using Git Flow commands.

### - 1. Prepare local repository

Before creating the `feature` branch, prepare your local repository.

1. Make sure you **don't have any changes** without committing or stashing.
2. Use a `git pull` to **update changes on the local repository**.

### - 2. Create your feature

Now, we are going to create a new feature using the next command of Git Flow in the Git bash. In `<TASK>` type the description of the task.

```bash
$ git flow feature start <TASK>
```

So, for example, if I have to start working on the new API, we would use the command `git flow feature start new_api` to start with the task. Remember using `_` to separate words, not spaces.

Immediately after typing this command, we are going to publish the branch on the remote repository using the next command:

```bash
$ git flow feature publish <TASK>
```

### - 3. Commit your changes

Now it's time to start developing your task! When you are done, commit your changes in separate commits.

1. First, **commit the 'code'** of the project. Better said, all changes not related to testing.
2. Then, **commit the test** related changes.

Use the next format of commit message.

````
<TASK_TITLE>
<TASK_DESCRIPTION>
````

### - 4. Finishing the feature

When you are done with your feature, you will have to finish it using the next Git Flow command. Ensure that you have committed all your changes in your `feature` branch before doing the next steps.

```bash
$ git checkout develop
$ git pull
$ git flow feature finish <TASK>
$ git push
```

**NOTE 1**: In Git bash, if a `Vi` screen is prompted, use button `ESC` and then type `:wq` to save and close the merge.

**NOTE 2**: Sometimes, when `develop` is a lot of commits ahead from the `develop` commit you created the feature, you will have to deal with conflicts. **If there are conflicts, Git Flow will NOT finish the feature so please, ensure that after resolving the conflicts and committing the merge you execute the finish command again.** Be sure that, **after resolving the conflicts, the project still compiles and works** as it should.

## More information

For more information there is [a web page](https://danielkummer.github.io/git-flow-cheatsheet/) explaining Git Flow's whole process.