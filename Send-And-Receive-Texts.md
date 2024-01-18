1. Inside `<Navbar/>`, we have an `Open Chat` button that changes the value of `isChatPanelVisible` to true.

2. If `isChatPannelVisible` is true, `<ChatPanel/>` is mounted/loaded (this logic is inside `<Routing/>`).

3. Inside `<ChatPanel/>`, there is a trigger to update whenever someone else texts, we also fetch the list of texts from the chatList of the currentboard here, we also have a function to go to the bottom of the chat list everytime we text something using a ref.

4. We have a component `<ChatMessage/>`, in that we pass each text and it displays them. 

(Basically every single thing related to chat is contained within `<ChatPanel/>` & `<ChatMessage/>`.)