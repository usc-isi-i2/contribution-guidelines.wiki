# Basic git usage

Please refer to [official git documentation](https://git-scm.com/doc).

For Git LFS, documentation is [here](https://git-lfs.github.com/).

# More resources
- An awesome step-by-step [tutorial](https://www.atlassian.com/git/tutorials/learn-git-with-bitbucket-cloud) by Atlassian
- [A git visual reference](http://marklodato.github.io/visual-git-guide/index-en.html)

# Git workflow

## Pull request

Official document is [here](https://help.github.com/categories/collaborating-with-issues-and-pull-requests/).

Typically, you need to do following steps:

1. Fork official repository, e.g., fork `usc-isi-i2/etk` to `GreatYYX/etk`.
2. Clone the forked repository to your machine. 
3. Set up upstream. Now the URL `origin` is pointing to your remote fork, you need to set up another URL which can be called `upstream` and it points to, in this case, `usc-isi-i2/etk`: `git remote add upstream https://github.com/usc-isi-i2/etk.git`.
4. Switch it the branch you need to work on, make changes, commit them, push into your remote repository.
5. Synchronize your branch to remote branch if you want to and **you should also do it before raising pull request**. What you need to do is `git fetch upstream`, then `git merge upstream/<branch-name>`. Resolve the conflicts if there are some, then push this synchronized commit to your remote repository.
6. Then raise a pull request from your remote repository to official's. After it, wait reviewers' further operation.
7. One thing to notice is that, if your pull request is not merged / closed and you have some new commits, just push them to your remote, you don't need to raise another one.
8. Understanding how [rebase](https://github.com/servo/servo/wiki/Beginner's-guide-to-rebasing-and-squashing) works makes your commit history more clear.

## Conventions

### Branch

- `master`: stable branch
- `development` / `dev`: unstable branch
- `feature/<feature-name>`: feature branch
- `fix/<fix-name>`: create a fix branch if it's a non-trivial fix.

Periodically clean up unused or out-of-date feature and fix branches.

### Tag

- Use tag as a way to do release. There are lots of form of versioning, pick one and use it consistently.

### Commit

- It would be better to start with `add`, `update`, `fix` in commit message.
- Please use meaningful commit message instead of `update1`, `important fix`, etc.
- Include issue id in commit message if it's something related to an issue.
- We don't have strict restriction about what should be in a commit, but if changes of the files are for one particular feature or fix, then they should be in one commit; otherwise, split them into different commits.

### Issue tracker

- Once the issue is solved, close it with a comment which includes the commit id.
- Open an issue if it's a new feature to add.

# Misc

- Use `.gitignore`, do not upload OS / IDE generated files like `.DS_Store` or `*.pyc`, do not use `git add .` unless you know what you are doing, make sure the files that you added and committed are your "real work".
- Don't practice git usage in official repositories or in your fork (unless you know how to clean up the commit history), create a new one to test.