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
5. Synchronize your branch to remote branch if you want to and **you should also do it before raising pull request**. What you need to do is `git fetch upstream`, then `git merge upstream/<branch-name>`. Resolve the conflicts if there are some, then push this synchronized commits to your remote repository.
6. Then raise the pull request from your remote repository to official's. Then wait reviewers' further operation.
7. One thing to notice is that, if your pull request is not merged / closed and you have some new commits, just push them to your remote, you don't need to raise another one.

## Conventions

### Branch name

### Commit message

### Issue tracker