[Git revert some commits for testing then go back to the head](#git-revert-some-commits-for-testing-then-go-back-to-the-head)  

## Git revert some commits for testing then go back to the head
### With git, how to go back two commits in my current branch and then return to the head

To navigate your Git commit history, you can move back to a previous state and then return to the most recent commit. The two primary commands for this are `git reset` and `git revert`, which function differently and are suited for different situations[^1].

### Going Back Two Commits

You can go back two commits by either rewriting the branch history with `git reset` or by creating new commits that undo the previous changes with `git revert`[^2].

**Using `git reset` (Rewriting History)**

The `git reset` command moves the current branch's `HEAD` pointer to a previous commit, effectively changing the branch's history[^2][^3]. This method is best suited for private branches that have not been shared with others[^4].

* **Soft Reset**: To go back two commits while keeping the changes from those commits in your working directory as unstaged changes, use a soft reset:

```bash
git reset HEAD~2
```

This command discards the last two commits but leaves your files as they were in the final state, allowing you to re-commit the changes differently[^5][^2].
* **Hard Reset**: To discard the last two commits and all the changes associated with them from both the staging area and your working directory, use a hard reset:

```bash
git reset --hard HEAD~2
```

Use this command with caution, as it permanently deletes the changes from your working directory[^1][^3].

**Using `git revert` (Preserving History)**

The `git revert` command undoes changes by creating new commits that are the inverse of the specified commits. This approach does not rewrite history and is the safer option for public or shared branches[^1][^4].

* To revert the last two commits, you can specify the range of commits to undo. The following command will create two new commits, each one undoing the changes from the last two commits respectively:

```bash
git revert HEAD~2..HEAD
```

* If you prefer to create a single new commit that undoes the changes from the last two commits, you can use the `--no-commit` option. This will apply the inverse changes to your working directory and stage them, allowing you to create one new commit[^5].

```bash
git revert --no-commit HEAD~2..HEAD
git commit -m "Revert the last two commits"
```


### Returning to the Head

How you return to your original `HEAD` position depends on the method you used to go back.

**After `git reset`**

When you perform an operation like `git reset` that moves the `HEAD` pointer, Git stores the previous `HEAD` position in a special reference called `ORIG_HEAD`[^2].

* To return to the state your branch was in before you ran `git reset`, you can simply reset back to `ORIG_HEAD`[^2]:

```bash
git reset --hard ORIG_HEAD
```


This will restore your branch pointer and working directory to the commit they were on before the initial reset[^2].

**After `git revert`**

The `git revert` command doesn't move your `HEAD`; it adds new commits on top of it[^2]. "Returning to the head" in this case means undoing the revert itself. You can achieve this by using `git reset` to remove the revert commits you just created.

* For example, if you created two revert commits, you can remove them with a hard reset[^2]:

```bash
git reset --hard HEAD~2
```


This command moves the `HEAD` pointer back two commits, effectively deleting the revert commits you just made.

<div style="text-align: center">⁂</div>

[^1]: https://betterstack.com/community/questions/how-to-revert-multiple-commits/

[^2]: https://opensource.com/article/18/6/git-reset-revert-rebase-commands

[^3]: https://superuser.com/questions/523963/how-can-i-revert-back-to-a-git-commit

[^4]: https://www.atlassian.com/git/tutorials/resetting-checking-out-and-reverting

[^5]: https://stackoverflow.com/questions/7932222/how-to-revert-two-commits-back-and-commit-only-good-stuff

[^6]: https://www.reddit.com/r/learnprogramming/comments/v4fauk/how_do_you_revert_your_code_back_to_your_last_git/

[^7]: https://www.reddit.com/r/git/comments/dvbb3o/how_can_i_go_back_to_an_older_commit_in_git_and/

[^8]: https://www.gitkraken.com/learn/git/problems/revert-git-commit

[^9]: https://stackoverflow.com/questions/42082338/git-checkout-switching-back-to-head

[^10]: https://teamtreehouse.com/community/how-go-back-to-my-last-commit-on-github-git-checkout-head-0e9457e

[^11]: https://leonardomontini.dev/git-move-commits-between-branches

[^12]: https://old-community.appsmith.com/t/how-do-i-revert-to-a-previous-commit-of-my-app/2191

[^13]: https://pieriantraining.com/git-tutorial-git-revert-multiple-commits/

[^14]: https://sentry.io/answers/revert-a-git-repository-to-a-previous-commit/

[^15]: https://git-scm.com/docs/git-reset

[^16]: https://www.youtube.com/watch?v=mSrxBJaJwGA

