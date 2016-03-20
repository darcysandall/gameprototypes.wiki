# Git Workflow

These are the steps that should be taken whenever using the Git repository for this project.
These instructions are for use with GitHub and Source Tree.

## 1. Cloning the Repository

Get repository URL from GitHub.

![Copying the git URL](Git/CopyingURL.png)

Go into **Source Tree** and click **Clone/New**.

![Cloning a repository](Git/CloningRepository.png)

Add the repository URL to the corresponding field and choose a file location on your computer to clone the repository.

![Cloning Details](Git/CloningDetails.png)

## 2. Making Changes

Create a new branch off master. Make sure the branch is being names correctly as per the **Branch Naming** guide.

To create a new branch ensure that the current branch you are on in master. To change to a branch, double click on it.

![Master branch](Git/MasterBranch.png)
 
Once on master, create a branch

![Branching](Git/Branching.png)
 
And name the branch.

![Branch naming](Git/BranchNaming.png)
 
When you are at a point where you want to commit your changes, click Commit.

![Commit](Git/Commit.png)
 
Only stage the files (or lines in files) that you want to be in your commit and add a meaningful commit message. Make sure that your commit message follows the commit message guidelines.

![Commit message](Git/CommitMessage.png)
 
Committing only commits your changes locally. To put your changes on the server, click Push.

![Push](Git/Push.png)

## 3. Preparing for Pull Request
 
**This step isn’t required but it is advised, especially if there has been changes to master that can affect your changes.**

It is possible that there has been changes to master since your branch was first created. To make sure that there are no problems when your changes are merged to master, the master branch should be merged into your branch.

To merge master back into your branch, change to the master branch and pull any changes into master to ensure master is up to date.

![Pull](Git/Pull.ong)

Change back to your branch, right click on master and select Merge master into current branch.

![Merging](Git/Merging.png)
 
Resolve any conflicts if there are any. If the conflicts are **Unity meta files**, **Resolve Using Theirs**. Then check the corresponding object and make sure that all references to other assets in the project are still correct.

## 4. Creating a Pull request 

**Before creating a pull request, it is advised to merge any changes to master into your branch to resolve any conflicts before the changes are in master.**

Pull requests can be created from GitHub or from Source Tree.

From **Source Tree**, right click on the branch and select **Create Pull Request…**.

![Creating a pull request from Source Tree](Git/SourceTreePullRequest.png)
 
From **GitHub**, go to **Code** > **Branches** and click on **New pull request**.

![Creating a pull request from GitHub](Git/GitHubPullRequest.png)
 
On the create a pull request page make the following changes.
1. Pick the branch to want to merge to, this will usually be master.
2. Pick the branch you want to merge the changes from, this will be the branch you were working on.
3. Give your pull request a title, this will usually be the branch name.
4. Enter a description stating what you have done.
5. Tag anyone that is interested, involved or reviewing in the description.
6. Add labels, these should be the same as the ones in Trello.
7. Assign a reviewer.

![Pull request detail](Git/PullRequestDetail.png)
 
Once the pull request has been approved by the reviewer, the **creator** of the pull request merges the changes.

![Merging a pull request](Git/MergingPullRequest.png)

## 5. Clean Up

**Only do this step one the pull request has been approved and the changes have been merged into master.**

Once the pull request has been merged, delete the branch. Remove it from GitHub and then delete it locally from Source Tree.

![Deleting a branch](Git/DeletingBranch.png)

## Branch Naming

When naming a branch the structure use should be ```prefix/[task number]branch_name```.

The prefix should be from the list below. Choose the prefix most related to the task, unless the task is a bug fix, where the bug prefix should always be used.

 
| Prefix        | Description | Example  |
| ------------- |-------------|-------------|
| enhancement   | A new feature was added, code improvement, feature enhancement. | enhancement/13_add_multiple_contoller_input |
| bug           | A fix for a bug. | bug/14_camera_breaks_when_player_respawns |
| animation     | Any animation related changes. | animation/36_chair_animation_controller |
| 3dmodelling   | Any 3D modelling changes that don’t involve animation. | 3dmodelling/12_building_models |
| 2dart         | Any 2D art changes. | 2dart/37_add_button_images |
| audio         | Any audio related changes. | audio/45_setup_level_audio |
| particles     | Any particle related changes. | particles/102_rain_particles |
| ui            | Any user interface related changes. | ui/34_pause_menu |
| investigate   | Any investigations and test changes. | investigate/41_networking |
| documentation | Any documentation changes. | documentation/61_i_cant_think_of_anything |

The task number is the number assigned to the task’s card in Trello. It can be found under the **Share and More…** section of the Trello card.

![Trello task number](Git/TaskNumber.png)

## Commit Messages

Prefix any commit messages with a # and the number of the task.

Keep the first line of the commit short and precise.

If more information needs to be added to the commit, add it further down.

![Example commit message](Git/ExampleCommitMessage.png)










