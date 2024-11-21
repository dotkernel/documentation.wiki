# Dotkernel development cycle

This article provides a step-by-step development guide starting from the creation of an issue to solving it in a pull request (PR).

We will use [Dotkernel API](https://github.com/dotkernel/api) as an example, so all the links mentioned below will be related to this repository.

You will encounter terms like:

* _repository_page_: https://github.com/dotkernel/api
* _repository_URL_: https://github.com/dotkernel/api.git
* _issues_page_: https://github.com/dotkernel/api/issues
* _actions_page_: https://github.com/dotkernel/api/actions
* _pull_requests_page_: https://github.com/dotkernel/api/pulls
* _example_issue_: https://github.com/dotkernel/api/issues/352

## Creating an issue

Go to the _issues_page_ and click on the `New issue` button.
Find the appropriate issue type that best describes the purpose of this new issue.
Fill in as many details as possible so that (you or another developer) who will work on the issue will get a full picture of the task at hand.

Once the details have been completed, click on the `Submit new issue` button.

As a result, you are taken to the page with the issue you just created (see the _example_issue_ with the id `352`).

## Working on an issue

On your local machine, clone the repository (if you already cloned the repository, skip the first 6 steps = start from step 7):
1. [browser] open the _repository_page_
2. [browser] click on the `<> Code` button
3. [browser] from the `HTTPS` tab, copy the _repository_URL_
4. [terminal] navigate to the directory where you want to work on the issue
5. [terminal] clone the repository using the below command (`dotkernel-api` is the directory name that will be created - you can change this, but make sure you use the same value with both this and the next command):
```shell
git clone https://github.com/dotkernel/api.git dotkernel-api
```
6. [terminal] navigate inside the directory using the below command:
```shell
cd dotkernel-api
```
7. by default you are on the default branch (the one you see when accessing the _repository_page_)
8. make sure your local repository is up-to-date by running:
```shell
git pull
```
9. create a new branch from the current branch by execting:
```shell
git checkout -b issue-352
```
The branch name `issue-352` is a result of concatenating `issue-` with the id of the issue you are working on (in our case, 352).

10. add necessary modification for fixing/completing the issue
11. test your modifications:

* run coding style checks:
```shell
composer cs-check
```

* run tests:
```shell
composer test
```

* run static analysis:
```shell
composer static-analysis
```

12. once all checks are passing, you can:

* stage the modified files (below command is an EXAMPLE - adapt it based on your file modifications):
```shell
git add src config/config.php
```
where `src` stages the whole src directory and `config/config.php` stages a specific file.
You can add as many files/directories as you want - the order does not matter.
* commit the staged files by running:
```shell
git commit -sm "Issue #352: Increased PHPStan memory_limit to 256M"
```
Note the commit message starts with `Issue` and references the issue this PR fixes by prefixing the issue id (352) with a `#` sign.
Then, after the `:` is the descriptive message informing the reader what the commit does:
* issue title is: `Increase PHPStan memory_limit`
* PR title is: `Increased PHPStan memory_limit to 256M`

13. push the commmit by executing:
```shell
git push
```
This will fail with the below message:
> fatal: The current branch issue-352 has no upstream branch.
> To push the current branch and set the remote as upstream, use
>
>     git push --set-upstream origin issue-352
>
> To have this happen automatically for branches without a tracking
> upstream, see 'push.autoSetupRemote' in 'git help config'.
instructing you to also set the upstream for your branch when pushing your code:
```shell
git push --set-upstream origin issue-352
```
After this, your branch with your modifications should be on the repository.

14. check the _action_page_, depending the repositoryyou should see some of these actions processing: `Continuous Integration`, `Qodana`, `Run Codecov checks` and `Run PHPStan checks`
15. if any of them fails, fix the error(s) and repeat steps 10-14
16. once all actions are passing, you can open a pull request

## Opening a pull request

Using your browser, navigate to the _pull_requests_page_ and click on the `New pull request` button.

You will see two dropdowns:
1. the one on the left is target branch = the branch that your code will be merged into
2. the one on the right is the source branch = your branch (`issue-352` in our case) - select your branch
Note also the arrow between the two dropdowns indicating the flow of operation.

Click the `Create pull request` button.

Under the `Add a title` label is the title of your pull request which should be autocompleted with your last commit message - if neeeded, you can modify this title to describe better what you modified.

(**Required**) You must add `Reviewers`. If you're not sure who to request a review from, these guys should be able to handle most cases:
* @arhimede
* @alexmerlin
* @MarioRadu
* @pinclau

(Optional) You may assign yourself under `Assignees`.

(Optional) You may add `Labels` if any of them fit your modifications.

(Optional) You may select `Milestone`s - if your issue is part of a milestone.

(**Required**) Under `Development` you must select the issue(s) that your pull request is fixing. (in our case issue #352: `Increase PHPStan memory_limit`)

Finally, click on the `Create pull request` button.
This will inform the reviewers that they can review your modifications.

If needed, they might request you to modify something on your branch.
If that happens, follow their intructions and then run through steps 10-15 from the previous section.

You can inform the reviewers that your modifications are ready for review by clicking on the double-arrow near their username (on your pull request).

Once they approve your PR, it will be merged and (if not needed anymore) your branch will be deleted.

### Note

If the PR was linked with issues (under `Development`), merging it will automatically close the linked issues.