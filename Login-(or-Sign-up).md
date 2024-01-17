
* Components that get triggered when users log in.
* User login => Using the button inside <SignedOutNavbar/>, which triggers the function in singInWithGoogle.js.
* After login, the navbar element is <Navbar/> (this component change occurs in <Routing/>).
  * After logging in, the <CloudBoardTriggers/> component fetches:
  * The list of boards of the current user (and store it inside the redux boardSlice)
* The current board for the user (and stores it inside the ProjectContext)
​
After logging in, if the currentboard property is present for the user, the <CloudTaskTriggers/> component fetches the list of tasks of the currentboard (and stores it inside the redux taskSlice)
It also fetches the isProjectManages property of the current board and stores it inside the ProjectContext.
* When the taskSlice gets updated, <TaskList/> fetches all the tasks from that, and renders them using <TaskSummary/>.