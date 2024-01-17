Components that get triggered when users reload.
* On reload => currentUser becomes null for a moment, and then it logs in.
* The change in auth triggers  the <CloudBoardTriggers/> component, and then it fetches:
  * The list of boards of the current user (and store it inside the redux boardSlice)
  * The current board for the user (and stores it inside the ProjectContext)
* After logging in, if the current board is present for the user, the <CloudTaskTriggers/> component fetches the list of tasks in the current board (and stores it inside the redux taskSlice). 
It also fetches the isProjectManages property of the current board and stores it inside the ProjectContext.
* When the taskSlice gets updated, <TaskList/> fetches all the tasks from that, and renders them using <TaskSummary/>.