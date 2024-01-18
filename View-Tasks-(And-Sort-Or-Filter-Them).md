1. When a task tracker is set as the currentboard, `<Dashboard/>` calls the `<TaskList/>` component.

2. Inside it, we fetch all the tasks of this board and then each of the task is displayed by passing each task's data inside `<TaskSummary/>` and rendering them.

3. We can sort and filter the tasks here also.

4. We can also expand each story to reach the `<TaskList/>` component.