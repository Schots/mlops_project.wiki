# 1 Intro
> *"Documentation is a love letter that you write to your future self."* - **Damian Conway**

Writing meaningful commit messages has the same philosophy. Is a love letter to your future self as well for all your team members. The reason is that a meaningful message helps to answer  “why?” and “how?” questions. This gives us more time in the day to do productive work[1].

# 2 Why is Important? 


> Commit messages are a way of communication between team members. Let’s say there’s a bug in the application which was not there before. To find out what caused the problem, reading the commit messages could be handy. The proper commit message can save a great deal of time finding the recent changes related to a bug.

> Being a new member of a team and working on projects we haven’t seen before has its challenges. If we have a task to add some logic to some part of the code, previous good commit messages can help us find out where and how to add the code.

> If we fix a bug or add a feature we will probably completely forget about it a month or two later. It’s not a good idea to think that if it’s not clear for others, they can ask us about it. Instead, we should provide proper commit messages for people to use as a resource in their daily work.


# 3 How to write good messages?

Which verb tense to use? Should be capitlazed or not? These questions are always upon debate. But there is some consensus in what you should think when you are writing a commit message. In essential, a commit message 
should have the following characteristics according to [1]:

- It should be understandable **even by seeing only the header of the message**
- It should be just enough, and not too detailed.
- It should be unambiguous.


Let's see some examples:

```
(Bad)
update readme.md
```

```
(Good)
docs: correct spelling of README.md
```

In this project, we are following the conventional commit message approach. This approach is suitable for a beginner because is easy to follow the guidelines. 
A conventional commit message has the following structure

```
prefix(optional scope): description

optional body

optional footer(s)
```

For example

```
feat: allow ml model to be trained on a different dataset
```

This indicates this commit introduces a new feature.

If you perform an isolated modification in the documentation (fixing 
a typo in the docstrings from a python method, creating an example etc) you should use the `docs` prefix.

```
docs: correct spelling on the docstrings
```

But don't be afraid of using the "wrong" prefix, it's ok to choose what you believe is more suitable 
for your case. 

## 3-a) How can I give context to my commits? Scope.

If you want to become a more advanced user you can use scope. The scope is a way to be more specific about what you are doing and can be used to organize a group of commits. Let's take a look at the following example

```
fix(model): remove the dependency on the sklearn library

Sklearn is not compatible with this model. Thus, we need to remove the dependency on sklearn.

```

## 3-b) How to draw attention to a specific commit?

Suppose you sent a pull-request containing several commits. How to communicate to reviewers that some commits should be carefully reviewed? That they need to read the entire message? One way to do this is to use the exclamation mark `!`.

Let's see  an example

```
fix!: remove pip 22.0.2 dependency

Changes present in this commit must be removed
after `pip-tools` team's solution regarding pip log bug 
be merged and released

Related to: https://github.com/jazzband/pip-tools/issues/1558

```

Let's take a look at another example

```
feat(model)!: implement a new model more efficiently


BREAKING CHANGE: This model can result in a **critical** performance loss
if the dataset is not well-represented. 

```

## 3-c) Resume: Table of prefix and the corresponding description 

Here we are going to show you two tables of prefixes and the corresponding descriptions. In the future, as we learn more about MlOps, we will keep adding more prefixes that we think are suitable for MlOps. 

This is the first table that is common to all Software Development Teams [2, 3]
| Prefix     | Title                    | Description                                                  |
| ---------- | ------------------------ | ------------------------------------------------------------ |
| `feat`     | Features                 | A new feature                                                |
| `fix`      | Bug Fixes                | A bug Fix                                                    |
| `docs`     | Documentation            | Documentation only changes                                   |
| `style`    | Styles                   | Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc) |
| `refactor` | Code Refactoring         | A code change that neither fixes a bug nor adds a feature    |
| `perf`     | Performance Improvements | A code change that improves performance                      |
| `test`     | Tests                    | Adding missing tests or correcting existing tests            |
| `build`    | Builds                   | Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm) |
| `ci`       | Continuous Integrations  | Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs) |
| `chore`    | Chores                   | Other changes that don't modify src or test files            |
| `revert`   | Reverts                  | Reverts a previous commit                                    |


The next table represents to us our current understanding of which prefixes (commit types) should be 
incorporated in the previous table to improve the quality of code evolution in MlOps projects.


| Commit Type | Title    | Description                      |
| ----------- | -------- | -------------------------------- |
| `model`     | ML Model | Changes and/or create a ML model |
 

This is the first table that is common to all Software Development Teams [2, 3]
| Prefix     | Title                    | Description                                                  |
| ---------- | ------------------------ | ------------------------------------------------------------ |
| `feat`     | Features                 | A new feature                                                |
| `fix`      | Bug Fixes                | A bug Fix                                                    |
| `docs`     | Documentation            | Documentation only changes                                   |
| `style`    | Styles                   | Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc) |
| `refactor` | Code Refactoring         | A code change that neither fixes a bug nor adds a feature    |
| `perf`     | Performance Improvements | A code change that improves performance                      |
| `test`     | Tests                    | Adding missing tests or correcting existing tests            |
| `build`    | Builds                   | Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm) |
| `ci`       | Continuous Integrations  | Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs) |
| `chore`    | Chores                   | Other changes that don't modify src or test files            |
| `revert`   | Reverts                  | Reverts a previous commit                                    |


The next table represents to us our current understanding of which prefixes (commit types) should be 
incorporated in the previous table to improve the quality of code evolution in MlOps projects.


| Commit Type | Title    | Description                      |
| ----------- | -------- | -------------------------------- |
| `model`     | ML Model | Changes and/or create a ML model |


# 4 References

[1]“Conventional Commits.” https://www.conventionalcommits.org/en/v1.0.0/ (accessed Jan. 31, 2022).

[2]T. Hombergs, “Writing Meaningful Commit Messages,” Feb. 22, 2021. https://reflectoring.io/meaningful-commit-messages/ (accessed Jan. 31, 2022).

[3] “Editing conventional-commit-types/README.md at master · pvdlg/conventional-commit-types,” GitHub. https://github.com/pvdlg/conventional-commit-types (accessed Feb. 02, 2022).
