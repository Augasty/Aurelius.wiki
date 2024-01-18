1. If you are the author of the task, the assignee or the task is open to all, and it is not locked (lockedBy = -1 or you, or current time has crossed lockedTill), then you can edit the task. (This logic is inside `<TaskDetails/>` component)

2. `<TaskSummary/>` is linked to `<TaskDetails/>` component, which decides whether you will go to `<TaskChange/>` or `<TaskView/>`.

3. Inside `<TaskChange/>`, data is updated and posted in firestore, and the change triggers `<CloudStoryTriggers/>` and `<CloudTaskTriggers/>`.

> When user enters `<TaskChange/>`, he updates the task's lockedBy with his id, and updates lockedTill with current time + 30sec.
> A setinterval inside `<TaskChange/>` updates lockedTill every 20sec, as long as you are in `<TaskChange/>`.
> On submit, lockedBy is reverted back to -1, to indicate that it's not locked.
> If the user leaves or closes the page, after 30 sec the lock will get invalid, as lockedTill won't get updated anymore, and lockedTill will be crossed by current time.

4. If you didn't meet the requirements (point no 1), you will be sent to `<TaskView/>`, where you can view the doc, it also updates the data in real time if another user changes the data while you are viewing it, using the triggers in `<CloudStoryTriggers/>` and `<CloudTaskTriggers/>`. (same logic as point 3).