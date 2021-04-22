## General Description
This is the specific folder that contains all components and services of the application.

## Structure

- [algorithm-page](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-algorithm-page) (`component`)
- [home-page](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-home-page) (`component`)
- [animations](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-animations)
- [routing](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-routing)
- [utils](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-utils)
- `algorithm-retrieval.service.spec.ts`
- `algorithm-retrieval.service.ts`
- `Algorithm.ts`
- `app.component.html`
- `app.component.scss`
- `app.component.spec.ts`
- `app.component.ts`
- `app.module.ts`

## File Explanation
#### `algorithm-retrieval.service.spec.ts`
Test file for the `AlgorithmRetrieval` service.

#### `algorithm-retrieval.service.ts`
The `AlgorithmRetrieval` service. Explained fully in the [corresponding wiki page](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Retrieval).

#### `Algorithm.ts`
The interface for the custom `Algorithm` data structure. Explanations for each field here can be found as part of the [Algorithm Retrieval Service help page](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Retrieval#problem-visualisation).

#### `app.component.html`
This is what replaces `<app-root>` in `index.html`. For this application, the only line in this file is:
```
<router-outlet></router-outlet>
```
This tells the application to render this page dependent on the route. I.e. the About page would be rendered for the URL `webpage/about`, whereas the feedback page would be rendered with URL `webpage/feedback`.

#### `app.component.scss`
The corresponding stylesheet file for `app.component.html`. This is empty as no styles need to be applied here.

#### `app.component.spec.ts`
The corresponding unit test file for `app.component.html`. No tests other than the testing of initial building is done here.

#### `app.component.ts`
The corresponding TypeScript file for `app.component.html`. The title of the application (in code) is defined here, however no logic is present.

#### `app.module.ts`
A very important file in the application where all additional modules are registered. To import an external module, `import` as you would a normal file, and then add under `declarations` or `imports`, dependent on what type of module it is.

For example, for the Angular Material components in the application, I took the import link from the Angular Material website and then added the module to the app module declarations.