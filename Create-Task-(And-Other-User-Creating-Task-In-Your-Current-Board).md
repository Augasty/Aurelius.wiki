1. If it is a project planner, the `<CreateTask/>` is inside the `<TaskContainerStory/>` component. If it is a task tracker, it is inside the `<Navbar/>`.

2. After adding all the relevant data, on clicking submit, a new task gets added in the board's taskList in firestore.

3. As the storyList subcollection in the currentboard gets updated (the story under which the task is created, gets updated), `<CloudStoryTrigger/>` fetches all the stories in the currentboard.

4. As the taskList subcollection in the currentboard gets updated, `<CloudTaskTrigger/>` is triggered and it then again fetches all the stories in the currentboard.

5. If some other user creates a task in the board you are currently in, `<CloudStoryTrigger/>` and `<CloudTaskTrigger/>` gets triggered due to the same reason.