# Working Together


## Introduction
To avoid issues with us clashing and causes a lot of merge conflicts we need to create test files.


## Why Test Files?

This allows us to make any number of scenes without messing up the actual level based scenes and we can make duplicate of the scenes and slowly merge them into a single scene to be ported into or agree for it to become part of the main list of scenes in the actual game.


## How do I create a Test File?

These files can be any type of resource that unity allows us to create whether it be
* Scripts
* Prefabs
* Scenes
* etc

You'll see there are some folders were we should put these test scenes / resources into. I'm not limiting the names though they should state as obvious as possible what the resource is.


## Creating Merge Request / Pull Request

An issue should be created first. Filling out the issue name and at least having 1 sentence for the description is okay to more though the more information in the description the better.

With the issue created you should be able to click on the link that says "Create Branch." This is nice as it will create the branch for you automatically and a number value related to the request created. You should be able to checkout the branch you want to work on.

Doing this will allow the merging of the scenes,tests, etc smoother and less prone to conflicts. This mostly applies to the unity project, scene, and settings more than the script code itself were this can be more easily investigated/reviewed and merged.

* git clone < project-name >
* git checkout < project-branch >


[With Unity opened]:

We can create our test scene (assume "Test Scene" as an example) that gets created

# Test/Review

* have someone test and report to Aire30 for merging since he will be the acting merge master to make sure things go in smoothly.
* Testing consist of making sure the test scene works and the other test scenes haven't broken unless expected (best to update them instead of leaving them broken if possible)
