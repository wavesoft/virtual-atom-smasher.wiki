The first thing to do before writing your own customisations is to create a customisation package. In this package you can organise your additions, both in code and resources. This section is a step-by-step guide to help you with this task.

## Step 1 - Fork the customisations repository

We already provide a boilerplate that you can use to write your customisations: https://github.com/wavesoft/vas-customisations

Visit the above repository and **fork** it to your own Github account. Virtual Atom Smasher can read your customisation files directly from Github, so it's better to have them organised there.

## Step 2 - Clone it to your computer

As with any other repository, use any git client to clone your repository to your computer. Now you are ready to start writing customisations in the game!

## Step 3 - Build CSS and commit

When you are ready to commit your changes, run the `update-css` script (found in the project's root directory) in order to compile the `.less` file to `.css`. You are now ready to commit!

Write a comment describing your actions, commit and synchronise with the Github repository. You can now test your changes!

## Step 3 - See your customisations

You can see your customisations right away, by visiting this url: 
```
http://test4theory.cern.ch/vas/#load=[your-github-username]
```

For example: http://test4theory.cern.ch/vas/#load=wavesoft

If you are using a different name for your Github repository use this url:
```
http://test4theory.cern.ch/vas/#load=[your-github-username]/[your-github-repository]
```

You can also specify a particular tag:
```
http://test4theory.cern.ch/vas/#load=[your-github-username]/[your-github-repository]/[tag]
```

*NOTE:* Bookmark your link, you are going to use it frequently through this tutorial.

***

[[Continue to Tutorial 4|Tutorial-4-Basics-of-a-Game-Screen]]