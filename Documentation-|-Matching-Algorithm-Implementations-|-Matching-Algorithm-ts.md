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
A map to the group1 agents as Objects (specifically the Agent object).

This will be in the form (for SM):
```
group1Agents = {
    "man1": {
        name: "man1",
        match: [A]
        ranking: [A, B, C, E, D]
    },
    ...
}
```

`match` is an array to accommodate HR (where there can be more than one match) as well as SM - i.e. so both can share the same code.

Both `match` and `ranking` will store the objects for women (for SM).

So, `man1` is currently matched to `womanA` and his preferences, from most liked to least liked: A, B, C, E, D.

#### `group2Agents: Map<String, Agent>`
Conversely from `group1Agents`, this will store the second group of agents (RHS). For SM, this would store the women in a similar format as the men.

#### `group1CurrentPreferences: Map<String, Array<String>>`
Stores the up-to-date preferences for all group 1 agents. For SM, is of the form:
```
group1CurrentPreferences = {
    "man1": [A, B, C, E, D],
    "man2": [D, E, A, C, B],
    ...
}
```

This is the data structure that is logged as part of the animation system. It may change during execution, but is used with a highlighting system to change the colour of these preferences when passed to the Canvas service.

#### `group2CurrentPreferences: Map<String, Array<String>>`
Similar to group1CurrentPreferences, but for group2. For SM, of the format:
```
group2CurrentPreferences = {
    "womanA": [4, 2, 1, 5, 3],
    "womanB": [1, 2, 3, 5, 4],
    ...
}
```

#### `originalGroup1CurrentPreferences: Map<String, Array<String>>`
Stores the original preferences (unchanged) of group1. This is for making stability checks at the end to ensure no errors occurred.

#### `originalGroup2CurrentPreferences: Map<String, Array<String>>`
Same as `originalGroup1CurrentPreferences` but for group2.

#### `currentLines: Array<Array<string>>`
An array of array of strings storing all of the lines that should be rendered to the Canvas service. Will be of the form (for SM):
```
currentLines = [
    ["1", "D", "green"],
    ["2", "B", "red"]
]
```
This will prompt the Canvas service to draw two lines: a green line between man1 and womanD, as well as a red line between man2 and womanB.

#### `currentlySelectedAgents: Array<string>`
Keeps track of all currentlySelectedAgents - that is, agents to be outlined green as described in [Visualisation](https://github.com/liamlau/individual-project/wiki/Design-%7C-Visualisation). For SM, will be of the form:
```
currentlySelectedAgents = ["4", "A"];
```
This will prompt the Canvas service to draw green outlines around man4 and womanA, letting a user know those agents are selected.

#### `relevantPreferences: Array<string>`
Similarly to `currentlySelectedAgents`, this array is used to toggle the visibility of agent preferences when the "Show Only Relevant Preferences" option is on. This attribute is in the same format as `currentlySelectedAgents`.

#### `algorithmSpecificData: Object`
This Object is for transferring any data not hard-coded into the system. In other words, anything not part of the base feature-set matching algorithms should be sent through this Object.

For example, the capacities for the hospitals in HR should be sent through this Object.

#### `algorithmData: AlgorithmData`
The returned Object from `run()`. Once processed, should contain all information to replay a matching algorithm animation.

#### `stable: boolean`
Boolean to denote stability: `false` == not stable, `true` == stable matching.

<hr>

## Methods

#### `initialise(numberOfAgents: number, numberOfGroup2Agents: number = numberOfAgents)`
Resets all class attributes to their intended original values.

#### `generateAgents()`
Takes the number of agents (group1 and group2) and populates the `group1Agents` and `group2Agents` maps with empty agents with names. Group1 agents are named numerically (man1, man2, man3, ...), whereas Group2 agents are named alphabetically (womanA, womanB, womanC, ...).

#### `generatePreferences()`
Randomly shuffles the agents of the opposite group for every agent and fills in their `ranking` attribute using the line:
```
this.group1Agents.get(agent.name).ranking = Array.from((new Map(this.group2Agents)).values());
```

#### `populatePreferences(preferences: Map<String, Array<String>>)`
Takes an argument, `preferences`, and uses that parameter to populate the agents. (system to allow user to edit preferences)

#### `shuffle(array: Array<Object>)`
Auxiliary function to shuffle an array.

#### `getGroupRankings(agents: Map<String, Agent>): Map<String, Array<String>>`
Returns the rankings of all agents of a particular group (group is passed in as parameter - group1Agents or group2Agents) as a Mapping.

#### `clone(mapIn: Map<String, Array<String>>): Map<String, Array<String>>`
Creates a deep copy of a map. Used in `update()` to ensure no shallow linking between variables when copying.

#### `update(step: number, stepVariables?: Object)`
The logging function used to populate the `commands` array in `algorithmData`.
```
let currentStep: Step = {
    lineNumber: step,
    freeAgents: Object.assign([], this.freeAgentsOfGroup1),
    matches: new Map(),
    stepVariables: stepVariables,
    group1CurrentPreferences: this.clone(this.group1CurrentPreferences),
    group2CurrentPreferences: this.clone(this.group2CurrentPreferences),
    currentlySelectedAgents: JSON.parse(JSON.stringify(this.currentlySelectedAgents)),
    currentLines: JSON.parse(JSON.stringify(this.currentLines)),
    algorithmSpecificData: JSON.parse(JSON.stringify(this.algorithmSpecificData)),
    relevantPreferences: JSON.parse(JSON.stringify(this.relevantPreferences)),
}

this.algorithmData.commands.push(currentStep);
```
This is all of the information required to render one Step/frame of the algorithm animation. Each attribute is explained in the [Algorithm Implementation Guide](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Implementation).

It was required to do `JSON.parse...`, `Object.assign`, and `clone(...)` in order to remove the linking of variables. Before, there existed a problem with shallow copies being made, so when a line such as:
```
preferencesAtThisTimeStep = this.group1CurrentPreferences
```
was run, at the end of execution, `preferencesAtThisTimeStep` would == `this.group1CurrentPreferences`, even long after assignment. This is due to, when assignment from one variable to another is done in TypeScript/JavaScript, only a reference to the variable is created - i.e. both referred to the same address, so even if I logged `this.group1CurrentPreferences` in line 2, it would change the logging unexpectedly.

#### `getMatches(): Map<String, Array<String>>`
Retrieves the matches between agents in the form of a map from the perspective of the group2 agents. I.e. (for SM):
```
matches = {
    "womanA": "man4",
    "womanB": "man1",
    ...
}
```

#### `findPositionInMatches(currentAgent: Agent, agentToFind: Agent): number`
Method for finding the position of an agent in another agent's preferences. For example:
```
womanA.rankings = [4, 1, 5, 3, 2]

findPositionInMatches(man1, womanA) == 1
```
This tries to find the agent in the other agent's **updated** preferences, so with something like EGS where preferences are deleted from lists, this will find the correct position from that.

#### `findPositionInOriginalMatches(currentAgent: Agent, agentToFind: Agent): number`
Same as `findPositionInMatches(...)` but uses the original preferences. This is for checking stability at the end of the algorithm.

#### `getLastCharacter(name: string)`
Retrieves the last letter of an agent name. E.g.
```
getLastCharacter("man1") == "1"
```
As all functions that take an agent as a string take the last character, this is exceedingly useful.

#### `checkArrayEquality(a: Array<string>, b: Array<string>)`
Compares equality of two arrays.

#### `removeArrayFromArray(a: Array<Array<string>>, b: Array<string>)`
Removes element Array of strings `b` from array of array of string, `a`. This is used for removing lines from `currentLines`.

#### `changePreferenceStyle(preferenceList: Map<String, Array<String>>, person: string, position: number, style: string)`
This is used to change the colour of preference in the animation. A Canvas colour interpretation system was implemented to read a particular string and draw the text of a certain colour.

This method takes:
- which side (this.group1CurrentPreferences(LHS)/this.group2CurrentPreferences(RHS))
- which agent
- which position of preferences to change colour
- which colour to paint this preferences ("green", "red" or "grey")

This works by replacing the current preference with `{<hex code of colour><preference id>}`. So, for example, to change 4 in `womanA`'s preference list to render green (#53D26F) as part of the animation:
```
group2CurrentPreferences = {
     womanA: [1, 2, 4, 3, 5],
     womanB: [5, 2, 4, 3, 1],
     ...
}

this.changePreferenceStyle(this.group2CurrentPreferences, "A", 2, "green");

this.group2CurrentPreferences == {
     womanA: [1, 2, {#53D26F4}, 3, 5],
     womanB: [5, 2, 4, 3, 1],
     ...
}
```
This new object would prompt the Canvas service to render 4 in womanA's preference list green.

#### `checkStability(allMatches: Map<String, Array<String>>): boolean`
Method to brute force check stability of a matching.

#### `getLastMatch(currentAgent: String, agentMatches: Array<String>): number`
Auxiliary method for checkStability to get the least liked match in an agent's preferences.

#### `abstract match(): AlgorithmData`
Abstract method implemented in child classes to perform algorithm logic and return the `algorithmData` object filled with commands.

#### `run(numberOfAgents: number, numberOfGroup2Agents: number = numberOfAgents, preferences: Map<String, Array<String>>): AlgorithmData`
Top level of `MatchingAlgorithm`: this is what's run from the Execution service in order to create agents, populate agents and run the algorithm. `algorithmData` is passed from `match()` to this, in order to be returned further again back to the Execution service.