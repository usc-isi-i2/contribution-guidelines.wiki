# Basic git usage

Please refer to [official git documentation](https://git-scm.com/doc).

For Git LFS, documentation is [here](https://git-lfs.github.com/).

# Git workflow

## Pull request

Official document is [here](https://help.github.com/categories/collaborating-with-issues-and-pull-requests/).

Typically, you need to do following steps:

1. Fork official repository, e.g., fork `usc-isi-i2/etk` to `GreatYYX/etk`.
2. Clone the forked repository to your machine. 
3. Set up upstream. Now the URL `origin` is pointing to your remote fork, you need to set up another URL which can be called `upstream` and it points to, in this case, `usc-isi-i2/etk`.
4. Switch it to different branches if needed, make changes, commit them, push into your remote repository.
5. Synchronize your branch to remote branch if you want to and **you should also do it before raising pull request**. What you need to do is `git fetch upstream`, then `git merge upstream/<branch-name>`. Resolve the conflicts if there are some, then push this synchronized commit to your remote repository.
6. Then raise a pull request from your remote repository to official's. After it, wait reviewers' further operation.
7. One thing to notice is that, if your pull request is not merged / closed and you have some new commits, just push them to your remote, you don't need to raise another one.

## Conventions

### Branch name

- `master`: stable branch
- `development` / `dev`: unstable branch
- `feature/<feature-name>`: feature branch
- `fix/<fix-name>`: create a fix branch if it's a non-trivial fix.

Periodically clean up unused or out-of-date feature and fix branches.

### Commit message

- Would be better to start with `add`, `update`, `fix`.
- Please use meaningful commit message instead of `update1`, `important fix`, etc.
- Include the issue id if it's something related to an issue.

### Issue tracker

- Once the issue is solved, close it with a comment which includes the commit id.
- Open an issue if it's a new feature to add.

# Misc

- Use `.gitignore`, do not upload OS / IDE generated files like `.DS_Store`, do not use `git add .`, make sure the files that you upload are your "real work".