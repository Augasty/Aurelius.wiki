1. User login => Using the button inside `<SignedOutNavbar/>`, which triggers the function in `SignInWithGoogle.js`. After login, the navbar element is `<Navbar/>` (this component change occurs in `<Routing/>`).

   Inside `SignInWithGoogle.js`, if the user is signing up, the users name is passed to firestore in that users collection as doc(with a `notificationList` subcollection).

2. On reload => currentUser becomes null for a moment, and then it logs in.

3. The change in auth loads the `<CloudBoardTriggers/>` inside the `<Routing/>` component. `<CloudBoardTriggers/>` triggers a function fetchBoard in it to fetch the list of the board of that user, and updates them in redux boardSlice. We also fetch the user's currentboard and update the local currentboard variable.

4. If the current board is a projectPlanner (property of the board  Changing the local currentboard triggers `<CloudStoryTriggers/>`, which fetches the stories of the current board and stores them in the redux storySlice.

5. Changing the local currentboard also triggers `<CloudTaskTriggers/>`, which fetches the tasks of the current board and stores them in the redux taskSlice.