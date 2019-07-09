State management is the core of the application and I used Redux for this. And since I didn't want to write action and reducers for each update, I decided to put some abstractions which would help me easily update my state. To achieve this goal I had to generalize the structure of my state. Since view should be a function of the state, I divided my state into two sections. Global and Scope.

While the global section will live throughout the application and all views will have access to update it, the scope section is specific to the view and is automatically cleared off when the user moves to another view.

To achieve this, each view will be injected with 4 props.  