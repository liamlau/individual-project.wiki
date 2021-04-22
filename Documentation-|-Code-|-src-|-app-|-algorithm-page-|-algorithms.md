A folder storing all of the files required to execute the matching algorithms for the application.

# Structure
- algorithms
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

# Folders
## abstract-classes
#### EgsOneToMany.ts

#### ExtendedGaleShapley.ts

#### GaleShapley.ts

#### [MatchingAlgorithm.ts](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Matching-Algorithm-Implementations-%7C-Matching-Algorithm-ts)

## algorithm-services
#### hr-resident-egs
The service for the resident-oriented version of the Hospitals/Residents problem.

#### smp-man-egs (`service`)
The service for the man-oriented, Extended Gale-Shapley version of the Stable Marriage problem.

#### smp-man-gs (`service`)
The service for the man-oriented, Gale-Shapley version of the Stable Marriage problem.

## interfaces
A folder storing all interfaces needed for matching algorithms.

#### `Agent.ts`
The interface for an Agent.
```
export interface Agent {
    name: string;
    match: Array<Agent>;
    ranking: Array<Agent>;
}
```

#### `AlgorithmData.ts`
Defining the structure of all data needed to render an animation.
```
export interface AlgorithmData {
    commands: Array<Step>;
    descriptions: Array<String>;
}
```

#### `Hospital.ts`
The interface for a Hospital (extends from `Agent`, adding availableSpaces).
```
export interface Hospital extends Agent {
    availableSpaces: number;
}
```

#### `Man.ts`
The interface for a Man (extends from `Agent`, adding lastProposed for Gale-Shapley algorithm.
```
export interface Man extends Agent {
    lastProposed: number;
}
```

#### `Step.ts`
Defines the data structure of a single Step, or frame of animation. All of these attributes are explained [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Implementation).
```
export interface Step {
    lineNumber: number;
    freeAgents: Array<String>;
    matches: Map<String, String>;
    stepVariables: Object;
    group1CurrentPreferences: Map<String, Array<String>>;
    group2CurrentPreferences: Map<String, Array<String>>;
    currentlySelectedAgents: Array<string>;
    currentLines: Array<Array<string>>;
    algorithmSpecificData: Map<string, Object>;
    relevantPreferences: Array<string>;
}
```