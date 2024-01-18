1. On clicking  the "Create Task Tracker" or "Create Project Planner" button: The `<CreateBoard/>` component passes the board name to firestore(with a dummy chatList, taskList and (if required) a storyList subcollection), inside the board collection, and current user's boards property. 

    It also sets the created board as the user's currentboard in firestore.
    If the chat box is visible (isRightPanelVisible = true), it is closed.

2. Sets the redux storySlice and taskSlice blank. ( This is done to prevent the old board data from showing for a moment when the new board is shown in screen)

3. Whenever the current user's boards property gets updated (done in step 1), the `<CloudBoardTriggers/>` triggers a function fetchBoard to fetch the list of the board of that user, and updates them in redux boardSlice. We also fetch the user's currentboard and update the local currentboard variable.

4. If the current board is a projectPlanner (property of the board  Changing the local currentboard triggers `<CloudStoryTriggers/>`, which fetches the stories of the current board and stores them in the redux storySlice.

5. Changing the local currentboard also triggers `<CloudTaskTriggers/>`, which fetches the tasks of the current board and stores them in the redux taskSlice.
