This folder holds all files related to routing in the app; where routing is moving from page to page and defining what components are linked to what URLs.

## Files

#### `algorithm-guard.ts`
This is a file that defines a "guard", that is a condition for a specific page being loaded. This condition is declared in this file:
```
if (this.algorithmService.currentAlgorithm) {
    return true; 
}
```
which, when used in `app-routing.module.ts`, blocks access to the algorithm animation page until an algorithm has been selected.

#### `algorithm-guard.spec.ts`
The test file for the algorithm page guard.

#### `app-routing.module.ts`
This is the file that defines all routes in the application - that is, which URL links to which components.

Routes are defined as part of an array:

```
const routes: Routes = [
  { path: '', component: HomePageComponent, children: [
    {
      path: '',
      component: HomeContentComponent,
      data: {animation: 'HomePage'}
    },
    {
      path: 'about',
      component: AboutContentComponent,
      data: {animation: 'AboutPage'}
    },
    {
      path: 'algorithms',
      component: AlgorithmContentComponent
    },
    {
      path: 'feedback',
      component: FeedbackContentComponent
    },
  ]},
  { path: 'animation', component: AlgorithmPageComponent, canActivate: [AlgorithmGuard] },
  { path: '**', redirectTo: '' },  // Wildcard route
];
```
with `path` denoting what needs to be after the website url for this component to appear. For example, for `localhost:4200`, with nothing after it, the `HomeContentComponent`. If the URL was `localhost:4200`, the `AboutContentComponent` would be shown instead.

Currently in the app, route changing has been set to be hidden, so additional route parameters aren't shown in the URL. This was a style decision and can be changed in the future. 