# Workflows in Bsafe
We will be encountering either of these workflows depending on which shoes you are in.

1. Developer Workflow
2. Reviewer Workflow

## Developer Workflow
This has three steps

1. Branch-out
2. Commit
3. Publish for Review

### Branch-out
When you are ready to start working on a new feature or a fix, you always create a new branch out of the latest master. Make sure you commit all the changes on your current (non-master) branch before doing the branch-out.

    $ git checkout master
    $ git pull --rebase    # get the latest on master
    $ git branch -b my-new-feature

Now you are good to work, make code changes.

### Commit
Done with your work? Great! now stage the files and commit them.

    $ git status    # just to give another round of look at edited files
    $ git add <fileOrFolder1> [<fileOrFolder2>...]    # stage the files or folders to commit
    $ git commit

`git commit` will open the `vi` editor by default. Write your commit message and just save-n-close the editor to do a successful commit. You can check more [tips and tricks on commit messages](https://help.github.com/categories/commits/) (like how to [how to close an issue via commit message](https://help.github.com/articles/closing-issues-via-commit-messages/))

### Publish for Review
This is done in two steps, first you push your commits to the remote and then you create a pull request.

To push your commits to the remote equivalent of your local branch, you need to

    $ git push origin my-new-feature

Now you are ready to create a pull request. And to do that, you need to open in browser, the project page on github.com (Eg: <https://github.com/goje87/bsafe-rid>) and click on pull requests link. Give a title to your pull request and a brief description if required. Apply labels, milestones as required and also assign it to your reviewer.

You are done with developer workflow. In case you need to make more changes (say you got a review comment asking for code change), you can get into your feature branch (`git checkout my-new-feature`) and repeat steps 'Commit' and 'Publish for Review' again... and again.


## Reviewer workflow
When you happen to check your fellow developers workflow, you wear these boots and follow three simple steps.

### Open the pull request
You would have received a mail when pull request was created or assigned. Just open the link in browser and the rest self explanatory.

### Review the code
Go through the diffs and commits. If required you can pull these changes in your machine and check if the new feature or fix is working as expected. Express yourself by commenting where ever required. 

If you happen to ask for a code change, then you need to wait until the developer does it and updates the pull request. And that is when you move to the next step.

### Merge the pull request
Once you feel everything is fine, merge the pull request (you'll find a button for that on the pull request page). And then you delete the remote feature branch (there's a button for that too!).