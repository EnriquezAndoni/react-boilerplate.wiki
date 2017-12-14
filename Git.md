# Git Commit Message Style Guide

## Table of contents

* [Introduction](#introduction)
* [Commit Messages](#commit-messages)
    * [Message Structure](#1.-message-structure)
    * [Type](#2.-the-type)
    * [Subject](#3.-the-subject)
    * [Body](#4.-the-body)
    * [Footer](#5.-the-footer)

## Introduction

This style guide acts as the official guide to follow in the project.

## Commit Messages

### 1. Message Structure

A commit messages consists of three distinct parts separated by a blank line: the title, an optional body and an optional footer. The layout looks like this:

```
type: subject

body

footer
```

### 2. Type

The type is contained within the title and can be one of these types:

  * feat: a new feature
  * fix: a bug fix
  * docs: changes to documentation
  * style: formatting, missing semi colons, etc; no code change
  * refactor: refactoring production code
  * test: adding tests, refactoring test; no production code change
  * chore: updating build tasks, package manager configs, etc; no production code change

### 3. Subject

Subjects should be no greater than 50 characters, should begin with a capital letter and do not end with a period.

Use an imperative tone to describe what a commit does, rather than what it did. For example, use change; not changed or changes.

### 4. Body

Not all commits are complex enough to warrant a body, therefore it is optional and only used when a commit requires a bit of explanation and context. Use the body to explain the what and why of a commit, not the how.

### 5. Footer 

The footer is optional and is used to reference issue tracker IDs.

```
Resolves: #123
See also: #456, #789
```

