1. When a project planner is set as the currentboard, `<Dashboard/>` calls the `<StoryList/>` component.

2. `<StoryList/>` fetches all the stories data from redux storySlice, and render each story as a `<TaskContainerStory/>` component.

3. Inside `<TaskContainerStory/>`, we fetch all the tasks data of the currentboard from taskSlice, and filter the tasks that are from the story this `<TaskContainerStory/>` is displaying.

4. Then each of the task is displayed inside the `<TaskContainerStory/>` by passing each task's data inside `<TaskSummary/>` and rendering them.

5. If you click on the `Expand` button, the `<TaskList/>` gets opened, in which we fetch all the tasks of this board, and and filter the tasks that are from the story and display them. We can sort and filter the tasks here also.

6.  Inside `<StoryList/>` there are filters and sorting buttons, which calls `formatStoryArray.js` to filter and sort stories when needed.