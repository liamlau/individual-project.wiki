The folder containing the bulk of the application: where the algorithm is executed and animated to the user.

# Structure
- algorithm-page (`component`)
    - [algorithms](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-algorithm-page-%7C-algorithms)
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
    - [animations](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src-%7C-app-%7C-algorithm-page-%7C-algorithms)
       - `algorithm-animation.service.ts`
       - `algorithm-animation.service.spec.ts`
    - services
        - [canvas](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Canvas-Service) (`service`)
        - [execution](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Execution-Service) (`service`)
        - [playback](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Playback-Service) (`service`)
    - algorithm-navbar (`component`)
    - animation-container (`component`)
        - agent-titles (`component`)
        - canvas-display (`component`)
    - animation-guide-dialog (`component`)
    - edit-preferences-dialog (`component`)
    - mat-animated-icon (`component`)
    - playback-controls (`component`)
    - sidebar (`component`)
        - alg-description (`component`)
        - execution-log (`component`)
        - free-agents (`component`)
        - pseudocode (`component`)

# Components
## Algorithm Page
![Group 19 (1)](https://user-images.githubusercontent.com/3074923/115784085-90485680-a3b5-11eb-8858-f0819b63a31e.png)

## Sidebar
![Group 23](https://user-images.githubusercontent.com/3074923/115784747-6e9b9f00-a3b6-11eb-9a4e-c91bc5d9455f.png)

## Animation Container
![Group 25](https://user-images.githubusercontent.com/3074923/115784973-c0442980-a3b6-11eb-80a9-1d346dcb329f.png)