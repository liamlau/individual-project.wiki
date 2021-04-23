The main container superclass all algorithms extend from. Contains common functions and attributes to act as a framework for animation.

## Instance Variables
#### `abstract group1Name: string`
Abstract variable for storing the name of the first (LHS) group. This will be defined in any subclass that extends from `MatchingAlgorithm`.

#### `abstract group2Name: string`
Abstract variable for storing the name of the second (RHS) group. This will be defined in any subclass that extends from `MatchingAlgorithm`.

#### `numberOfAgents: number`
Number of agents for the first (LHS) group. This is separate to `numberOfGroup2Agents` because these two variables can differ for the Hospitals/Residents Problem.

#### `numberOfGroup2Agents: number`
Number of agents for the second (RHS) group.

#### `freeAgentsOfGroup1: Array<String>`
An array of the free agents of the first group. We only check if all proposers are free, so freeAgents of group 2 is not required. This will be in the form of (for SM):
```
freeAgentsOfGroup1 = [man1, man2, man3...];
```

#### `group1Agents: Map<String, Agent>`

#### `group2Agents: Map<String, Agent>`

#### `originalGroup1CurrentPreferences: Map<String, Array<String>>`

#### `originalGroup2CurrentPreferences: Map<String, Array<String>>`

#### `group1CurrentPreferences: Map<String, Array<String>>`

#### `group2CurrentPreferences: Map<String, Array<String>>`

#### `currentLines: Array<Array<string>>`

#### `currentlySelectedAgents: Array<string>`

#### `relevantPreferences: Array<string>`

#### `algorithmSpecificData: Object`

#### `algorithmData: AlgorithmData`

#### `stable: boolean`

## Methods

#### `initialise(numberOfAgents: number, numberOfGroup2Agents: number = numberOfAgents)`

#### `generateAgents()`

#### `generatePreferences()`

#### `populatePreferences(preferences: Map<String, Array<String>>)`

#### `shuffle(array: Array<Object>)`

#### `getGroupRankings(agents: Map<String, Agent>): Map<String, Array<String>>`

#### `clone(mapIn: Map<String, Array<String>>): Map<String, Array<String>>`

#### `update(step: number, stepVariables?: Object)`

#### `getMatches(): Map<String, Array<String>>`

#### `findPositionInMatches(currentAgent: Agent, agentToFind: Agent): number`

#### `findPositionInOriginalMatches(currentAgent: Agent, agentToFind: Agent): number`

#### `getLastCharacter(name: string)`

#### `checkArrayEquality(a: Array<string>, b: Array<string>)`

#### `removeArrayFromArray(a: Array<Array<string>>, b: Array<string>)`

#### `changePreferenceStyle(preferenceList: Map<String, Array<String>>, person: string, position: number, style: string)`

#### `checkStability(allMatches: Map<String, Array<String>>): boolean`

#### `getLastMatch(currentAgent: String, agentMatches: Array<String>): number`

#### `abstract match(): AlgorithmData`

#### `run(numberOfAgents: number, numberOfGroup2Agents: number = numberOfAgents, preferences: Map<String, Array<String>>): AlgorithmData`