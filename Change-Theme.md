1. Inside `<Theme/>`, we fetch `isDarkMode` from `ProjectContexts` and toggle its value.

2. Inside `<Routing/>` we add and remove the property `dark` from the container divs `data-theme`.

3. Inside `App.css` we store all the dark data-theme specific styles, which get used when data-theme becomes dark.