This is where all of the source code for the project is located. The structure is shown below. Click on a folder/component/service to see what the files in that folder are used for! I've done my best to document every file to the best of my ability.

All components have the file structure:

- about-content
    - `about-content.component.html`
    - `about-content.component.scss`
    - `about-content.component.spec.ts`
    - `about-content.component.ts`

and as such, will be labelled as (`component`) instead of that being explicitly typed out for most cases.

Likewise, services will be denoted (`service`) and have the form:

- canvas
    - `canvas.service.spec.ts`
    - `canvas.service.ts`

After the structure, I'll explain the files that are in this base directory.

## Structure
- [app](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app)
    - [algorithm-page](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-algorithm-page) (`component`)
        - [algorithms](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-algorithm-page-%7C-algorithms)
        - [animations](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-algorithm-page-%7C-animations)
            - abstract-classes
                - `EgsOneToMany.ts`
                - `ExtendedGaleShapley.ts`
                - `GaleShapley.ts`
                - `MatchingAlgorithm.ts`
            - algorithm-services
                - hr-resident-egs (`service`)
                - smp-man-egs (`service`)
                - smp-man-gs (`service`)
            - interfaces
                - `Agent.ts`
                - `AlgorithmData.ts`
                - `Hospital.ts`
                - `Man.ts`
                - `Step.ts`
            - services
                - [canvas](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Canvas-Service) (`service`)
                - [execution](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Execution-Service) (`service`)
                - [playback](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Playback-Service) (`service`)
        - algorithm-navbar (`component`)
        - animation-container (`component`)
            - agent-titles (`component`)
            - canvas-display (`component`)
        - animation-guide-dialog (`component`)
        - code-display (`component`)
        - edit-preferences-dialog (`component`)
        - mat-animated-icon (`component`)
        - playback-controls (`component`)
        - sidebar (`component`)
            - alg-description (`component`)
            - execution-log (`component`)
            - free-agents (`component`)
            - pseudocode (`component`)
    - [home-page](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-home-page) (`component`)
        - about-content (`component`)
        - algorithm-content (`component`)
            - algorithm-card (`component`)
        - feedback-banner (`component`)
        - feedback-content (`component`)
        - home-content (`component`)
        - icon-banner (`component`)
        - navbar (`component`)
    - [animations](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-animations)
        - `fadeAnimation.ts`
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
- [assets](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-assets)
    - animations
        - `algAnimation.mp4`
        - `descriptions.mp4`
    - images
- [environments](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-environments)
    - `environment.prod.ts`
    - `environment.ts`
- [stylings](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-stylings)
    - `_colors.scss`
    - `_fonts.scss`
- `customAngularTheme.scss`
- `favicon.ico`
- `index.html`
- `main.ts`
- `polyfill.ts`
- `styles.scss`
- `test.ts`

## File Explanation

### `customAngularTheme.scss`
A custom "hack" file to change the default Angular theme to the colours I wanted. I should have used [this](https://material.angular.io/guide/theming) to change the colours, but I didn't actually get round to it! Just ended up copying the original and using CTRL+F to replace all the colours I wanted.

Changes the original purple to blue and the accent colour to black to match a Google type theme for components.

### `favicon.ico`
The favicon for the web app! I haven't changed this from the original Angular web app favicon, so it is currently this:

![favicon - Copy](https://user-images.githubusercontent.com/3074923/115609426-6b81af80-a2df-11eb-9e12-0a18b3849164.png)

Feel free to change this to whatever you feel would be more appropriate! I never got round to it unfortunately!

### `index.html`
The root `html` file for the project. This is where all of the `html` starts for the project - line 20:
```
<app-root></app-root>
```
denotes this is where the Angular template code specified will be placed. This is auto-generated, and you generally shouldn't change this file (only for adding libraries (JS, SCSS, CSS).

### `main.ts`
Auto-generated root TypeScript file for the Angular app to work.

### `polyfill.ts`
Auto-generated root TypeScript file for the Angular app to work.

### `styles.scss`
Base `scss` stylesheet that applies to every `HTML` template in the application. Global styles go here.

### `test.ts`
Auto-generated root TypeScript file for Angular tests to work.