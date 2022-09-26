# Welcome!

You should find all the info related to [getting started](## Getting Started) and working on the project here. Use the `right side bar` to navigate sections.

> Maintaining this is going to be an ongoing process so if you need something added here or for us to answer any questions, let us know.

## Page Info
> Some pages may not be published yet. 

- [Getting Started](home/getting-started) - How to import your game into the Quander Realm project and get into the workflow we've set up.  
- Wrapper Release Notes - Whenever a new wrapper version is released, this page should be updated with a few notes on it.  
- [Branching Strategy](branching-strategy) - Info about what branches to pull, merge, work on, and push
- [Technical Requirements](technical-requirements) - Guidelines to follow to make sure the game runs smoothly and without affecting each other's minigames.

## Getting Started
# Overview

At the end of this process, you would have the Quander Realm project cloned, our latest changes and your game coexisting in the same unity project on your own branch, and be set up in the project's workflow to be able to continue working on your game without it affecting Filament's code or the code of other student dev teams.

# Steps

### 1. Get familiar with the [Branching Strategy](branching-strategy)

That page will explain the general workflow including which branch you pull wrapper changes from, which one you'll work in, and which you'll push changes to.

### 2. Clone your minigame branch and other branches you'll need to interact with

Clone the repo and checkout the `minigame/<your minigame name>` branch (e.g. `minigame/blackbox` for the blackbox minigame). In the list of branches, find the ones called `wrapper` and `integration` and pull them too.

### 3. Merge latest changes from the `wrapper` branch

Once merged, commit and push your changes.

### 4. Export your entire game as a package

> Make sure you're existing project has been upgraded to Unity `2021.2.10f1`

Open your existing project and from the top menu, select `Assets > Export Package`

##### a. Include everything, dependencies too

For now, in the _Export Unity Package_ window that follows, click `All`, and make sure `Include Dependencies` is selected. Then click export.

> You might have to come back to this step later if there are issues while importing your package.

### 5. Import your minigame package

In your newly cloned Quander Realm project, select `Assets > Import Package > Custom Package`. Find the package you exported from your old project.\
This time, in the _Import Unity Package_ window, **Don't** click on `All`, instead, manually go through the list to make sure everything your game needs is included.\
This is because Unity would have automatically unselected assets (such as the TextMeshPro package) that already exist in the project and it's better to exclude doubles of assets.

##### a. Make sure everything is in your minigame's root folder

At this point, you should have just a few folders in your project view. `Assets`, `Assets/_Wrapper`, `Assets/<minigame name>`, `Packages`, and a few other extras.\
The import process would have placed all your stuff under the `Assets` folder. Move all your assets to the `Assets/<minigame name>` folder.\
If your game makes use of _Shared Unity Folders_ like `Resources` or `StreamingAssets`, follow the guidelines for [Naming Conventions](technical-requirements#naming-convention) in the [Technical Requirements](technical-requirements) doc.

### 6. Test your game

If the import is successfully completed, your game should be ready to play in just a couple of steps.

##### a. Add your scenes to "Scenes to Build"

From the Top Menu, select `File > Build Settings`, and in the "Scenes to Build" area, drag and drop all the scenes your game uses.

##### b. Set your minigame's scriptable object's starting scene

Under the `Assets/_Wrapper/Objects` folder, click on the object named after your minigame, and in the inspector, set the "Start Scene" variable to the name of the starting scene of your minigame.

##### c. Hit Play

Start the game, making sure you're on the "S_MainScene" scene. Then just click on your minigame's button. This should let you start and run your minigame.