In this short guide I will explain quickly how to contribute in the development of the game.

## Step 1 - Fork!

That's right, go to the github page of the virtual atom smasher project and click `fork`. This will create a clone of the project in your own personal repository.

You can now start developing without fear of breaking anything!

## Step 2 - Change

You can now use your repository as any regular git repository. Change, push changes to your repository and commit. 

## Step 3 - Pull request

If you think you have done some great work and you would like to share it with the developers, you will need to create a `Pull Request`. To do so, you will first need to make sure that your repository is up-to-date with the upstream. 

Run the following to synchronise your local repository ([Check this for more details](https://help.github.com/articles/syncing-a-fork/)):

```
git fetch wavesoft
git checkout master
git merge wavesoft/master
```

If you have changed way more than the ones that you should, you might encounter some `conflicts` that you will have to fix manually. This means that some changes that you did cannot be automatically merged by Git and you will need to provide a solution to that.

Read [this article on how to resolve conflicts in git](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/).

You are now ready to create a pull request. Synchronise your local changes and go to your github page. From there, click `Create Pull Request`. Write down a short log regarding what you changed and click submit.

We will take care from that point onwards.
