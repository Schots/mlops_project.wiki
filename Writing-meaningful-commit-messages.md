
> *"Documentation is a love letter that you write to your future self."* - **Damian Conway**

Writing meaningful commit messages has the same philosophy. Is a love letter to your future self as well for all your team members. The reason is that a meaningful message helps to answer  “why?” and “how?” questions. This gives us more time in the day to do productive work[1].

## Why is Important? 


> Commit messages are a way of communication between team members. Let’s say there’s a bug in the application which was not there before. To find out what caused the problem, reading the commit messages could be handy. The proper commit message can save a great deal of time finding the recent changes related to a bug.

> Being a new member of a team and working on projects we haven’t seen before has its challenges. If we have a task to add some logic to some part of the code, previous good commit messages can help us find out where and how to add the code.

> If we fix a bug or add a feature we will probably completely forget about it a month or two later. It’s not a good idea to think that if it’s not clear for others, they can ask us about it. Instead, we should provide proper commit messages for people to use as a resource in their daily work.


## Characteristics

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
feat: allow provided config object to extend other configs

`extends` key in config file is now used for extending other config files
```

This indicates this commit introduces a new feature.

If you perform an isolated modification in the documentation (fixing 
a typo in the docstrings from a python method, creating an example etc) you should use the `docs` prefix.

```
docs: correct spelling of CHANGELOG
```

You can use any of the following prefixes

```
"feat","fix","ci","revert","model","docs","style","refactor","test" or "perf"
```

But don't be afraid of using the "wrong" prefix, it's ok to choose what you believe is more suitable 
for your case. 

If you want to become a more advanced user you can take some time to study here[2] about scope

```
feat(lang): add polish language

```

or the `!` mark 
```
fix!: remove pip 22.0.2 dependency

Changes present in this commit must be removed
after `pip-tools` team's solution regarding pip log bug 
be merged and released

Related to: https://github.com/jazzband/pip-tools/issues/1558

```
The exclamation mark `!` means that this commit is really important and the people reviewing or working on the project should read the ​ commit carefully.

## References
[1]“Conventional Commits.” https://www.conventionalcommits.org/en/v1.0.0/ (accessed Jan. 31, 2022).

[2]T. Hombergs, “Writing Meaningful Commit Messages,” Feb. 22, 2021. https://reflectoring.io/meaningful-commit-messages/ (accessed Jan. 31, 2022).
