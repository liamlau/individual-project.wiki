## Component/Service Diagram

As we are using Angular, the app will be made of components and services.

![individualProjectArchitecture](https://user-images.githubusercontent.com/3074923/103371054-67c6e480-4ac6-11eb-9037-dc6a4ac0e01d.png)

_Note: ... denotes the component/service template can be duplicated for an arbitrary number of different algorithms_

## Explanation

Angular apps are composed of components and services. Components are any unique part of the screen, and services are essentially a class that fulfils a role.

So in my architecture diagram, **index.html** is made up of **app.component.html**, which is then made up of **algorithm-page.component**, which is _then_ made up of **variable-display**, **playback-controls** and **code-display** (all components).

For each algorithm, there are also algorithm-variables and algorithm-code components that specify the way the variables and code is, and/or should be formatted for each specific algorithm.

All components have internal TypeScript logic, and some use dependency injection to inject services (like I have done with algorithm-page, playback-controls and code-display). These components use the **PlaybackService**, which itself uses ExecutionService, which then uses an algorithm specific service (for each unique algorithm) to pass data to different parts of the application.