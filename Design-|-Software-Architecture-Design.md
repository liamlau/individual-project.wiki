## Component/Service Diagram

As we are using Angular, the app will be made of components and services.

![individualProjectArchitecture](https://user-images.githubusercontent.com/3074923/103371054-67c6e480-4ac6-11eb-9037-dc6a4ac0e01d.png)

_Note: ... denotes the component/service template can be duplicated for an arbitrary number of different algorithms_

## Explanation

Angular apps are composed of components and services. Components are any unique part of the screen, and services are essentially a class that fulfils a role.

So in my architecture diagram, **index.html** is made up of **app.component.html**, which is then made up of **algorithm-page.component**, which is _then_ made up of **variable-display**, **playback-controls** and **code-display** (all components).