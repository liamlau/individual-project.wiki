The folder containing the bulk of the application: where the algorithm is executed and animated to the user.

# Structure
- algorithm-page (`component`)
    - algorithms
    - animations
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
        - canvas (`service`)
        - execution (`service`)
        - playback (`service`)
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

# Components
## Algorithm Page
![Group 19 (1)](https://user-images.githubusercontent.com/3074923/115784085-90485680-a3b5-11eb-8858-f0819b63a31e.png)

## Sidebar

## Animation Container

## Playback Controls