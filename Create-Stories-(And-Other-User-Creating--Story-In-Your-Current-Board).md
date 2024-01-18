1. Inside `<Navbar/>`, if isProjectPlanner == true,`<CreateStory/>` component is present.
2. Inside the `<CreateStory/>` component, on submit, it creates a story in firestores under boards collections' currentboard doc's storyList subcollection.
3. Whenver any property in the currentboard gets changed, `<CloudStoryTrigger/>` fetches all the stories in the currentboard.
4. If someone else creates a story, for the same logic as point 3, `<CloudStoryTrigger/>` will fetch all the stories in the currentboard.