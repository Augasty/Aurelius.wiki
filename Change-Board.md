1. When we change the current board (using the `<DropDown/>` which is a part of the `<Navbar/>`), inside the `<DropDown/>`, the selected board is updated as the user's currentboard in firestore, and in the local currentboard variable (which is stored inside `<ProjectContexts/>`)

2. Sets the redux storySlice and taskSlice blank. ( This is done to prevent the old board data from showing for a moment when the new board is shown in screen)

3. Whenever the current user's data inside the *users* collection gets updated (done in step 1), the `<CloudBoardTriggers/>` triggers a function fetchBoard to fetch the list of the board of that user, and updates them in redux boardSlice. We also fetch the user's currentboard and update the local currentboard variable.

4. If the current board is a projectPlanner (property of the board), Changing the local currentboard triggers `<CloudStoryTriggers/>`, which fetches the stories of the current board and stores them in the redux storySlice.

5. Changing the local currentboard also triggers `<CloudTaskTriggers/>`, which fetches the tasks of the current board and stores them in the redux taskSlice. Here we also fetch whether the currentboard is projectPlanner or not.
