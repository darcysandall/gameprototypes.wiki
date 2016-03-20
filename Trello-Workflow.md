# Trello Workflow

This steps should be taken whenever interacting with the Trello Production board for this project. It is ideal that the Trello board keeps up to date with the current status of the project so that all team members can know what tasks are being addressed.

There are a number of lists in the Trello Board, this is what each of the lists mean:

| List        | Description |
| ----------- |-------------| 
| Backlog     | Tasks that have been considered/decided for the project but are not planned to be started soon. |
| To Do       | Tasks that will be done and that have priority. |
| In Progress | Tasks that are currently being worked on. |
| In Review   | Tasks that have been completed and are currently in pull request or being tested. |
| Done        | Tasks that have passed pull request and are now merged into the current production branch. |

## Creating a Task

First create a card for the task.

![Creating a card image](Trello/CreatingTask.png)

Then edit then contents for the task.
Add a description that includes what the task is supposed to accomplish and any other information about the task.

![Adding description to card image](Trello/TrelloAddDescription.png)

Add a checklist of all the known requirements to complete the task.

![Adding checklist image](Trello/TrelloAddRequirements.png)

Add all labels that apply to the task.

![Adding labels image](Trello/TrelloLabels.png)

If a task needs has decided to have priority and needs to be completed soon place it in the **To Do** list, otherwise place it in the **Backlog **list.

![Where to place the card image](Trello/TrelloCardPlacement.png)

If it has been decided which team member(s) that will work on the task, assign them to card.

![Adding members image](Trello/TrelloAddMembers.png)

## Starting a Task

When starting a task, assign the team members to the card if it has not already been done.

![Adding members image](Trello/TrelloAlreadyAddedMembers.png)

And move it to the **In Progress** list.

![In progress image](Trello/TrelloInProgress.png)

## Working on a Task

While working on a task tick off requirements.

![Completing requirements image](Trello/TrelloCompletingRequirements.png)
 
And add any necessary comments. If it was a bug related task make sure to write what caused the bug and what needed to be done to fix it.

![Adding comments image](Trello/TrelloAddingComments.png)
 
Ensure to contact team members directly to inform them if there is any extra work required by them on a task that multiple team members are working on.

## Completing a task

When a task in completed an in pull request, move the task to **In Review**.

![In review image](Trello/TrelloInReview.png)
 
Once the task has finished being reviewed and is merged to the master branch, move it to **Done**.

![Done image](Trello/TrelloDone.png)

