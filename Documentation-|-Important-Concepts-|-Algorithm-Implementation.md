This page will walk you through algorithm implementation and all of the things you need to keep in mind to make everything integrate properly!

To start, this [page](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Matching-Algorithm-Implementations-%7C-Matching-Algorithm.ts) goes through the MatchingAlgorithm abstract class in full detail. Read it if you want more context about what things do, but this page will give you a high-level overview.

## Process
For an animation to be displayed to the user:
- `PlaybackService` asks `ExecutionService` for all of the "frames" required to render an animation
- `ExecutionService` doesn't immediately have this, so it goes to the `AlgorithmRetrievalService` for the reference to the algorithm service to execute
- Using polymorphism, the `ExecutionService` runs the `run(...)` method of the service from the `AlgorithmRetrievalService`
- The result of the `run(...)` method is an array of the `Step` command, or in other words, the frames required to render the animation

Let's go into more detail about what make up a `Step` of the animation below.

## Step
#### `lineNumber`
An integer denoting the current line of pseudocode this command points to. This is used for highlighting lines of pseudocode as well as step-by-step explanations.

#### `freeAgents`
A string array storing the proposing agents without a match. This is shown to the user as part of the sidebar in the algorithm page.

#### `stepVariables`
A map used to link placeholders defined by a developer to variables - explained more [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Retrieval).

#### `group1CurrentPreferences`
A <String, Array<String>> map of either group 1 or group 2's preference lists. These preferences are stored in the form:
```
1: [A, B, C, D, E], 2: [B, C, D, A, E], ...
```

#### `group2CurrentPreferences`
The same as group1CurrentPreferences, but for group2!

The CanvasService utilises these mappings to draw preferences.

#### `currentlySelectedAgents`
An array of all agents currently being processed at that particular time step of execution. For the Hospitals/Residents Problem, pushing 5 to currentlySelectedAgents will cause the CanvasService to draw a green border around resident5 - denoting this resident is currently selected as part of the algorithm.

#### `currentLines`
An array of Array<string> of all lines to be drawn between agents at this time step. Lines are of the form: [LHS agent, RHS agent, colour of line]. So, when a green line is to be drawn between man3 and womanA, [3, A, "green"] would be added to currentLines.

#### `algorithmSpecificData`
This is an object designed to pass information to the canvas for matching algorithms with ``extra'' information, such as each hospital's capacity for the Hospitals/Residents algorithm. In this case, the capacities for each hospital are stored in a map:

```
  {A: 3, B: 3, C: 2, D: 2, E: 2}
```

The same highlighting technique is used here to denote a hospital has admitted its max capacity of residents. I.e. If hospitalA were to be matched with three residents, the value for the key A would be changed to {#53D26F3} as shown below:

```
  {A: {#53D26F3}, B: 3, C: 2, D: 2, E: 2}
```

#### `relevantPreferences`
This is an array that tells the CanvasService for which agents to draw their preferences for. This system works in a similar fashion to currentlySelectedAgent. Pushing 5 to the relevantPreferences array in the Hospitals/Residents Problem will cause resident5's preference to show even if the ``Only Show Relevant Preferences'' button is toggled.

## Logging
So now we know how playback works in a system, with an array of `Steps`; but how do we get that array of steps?

To do this, we have to think about what we want to log. We want to update the animation at each new pseudocode line, so this was done in the implementation of algorithms. The `update` function from `MatchingAlgorithm`, as explained in the [appropriate page](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Matching-Algorithm-Implementations-%7C-Matching-Algorithm-ts), creates a new `Step` object with all of the relevant information at that time step and appends it to the `commands` array to be returned to the Execution (for description generation), and then `PlaybackService`.

As we log information between pseudocode lines, it should look something like this:

```
match(...) {
    <logic for line 1 of pseudocode>
    this.update(1);
    <logic for line 2 of pseudocode>
    this.update(2);
    ...
}
```

So, effectively the `update` function takes a **snapshot** of the algorithm at that time, allowing us to "replay" it with the Playback and Canvas services.

## High-Level Overview
To understand this concept further, let's go through a high-level breakdown of the Gale-Shapley algorithm.

Here, AlgorithmData is defined in `MatchingAlgorithm` to be:
```
algorithmData: AlgorithmData = {
    commands: new Array(),
    descriptions: new Array()
}
```
Where `descriptions` will just be an empty array until populated in `ExecutionService`.

Matching algorithm:
```
match(): AlgorithmData {
    // initialisation happens before match()
    this.update(1);

    while (should still match) {
        this.currentlySelectedAgents = [];    // this clears the agents that are currently highlighted in green
        this.relevantPreferences = [];    // this clears the agents that are shown when "Only Show Relevant Preferences" is toggled

        <logic for line 2 in pseudocode>
        this.update(2, {"%man%": man.name});

        <logic for line 3 in pseudocode>
        this.currentLines.push([man["name"].substring(3), woman["name"].substring(5), "red"])    // draws a red line between current man and woman
        change man preference preference colour with this.changePreferenceStyle(...);    // highlight woman's letter in man's preference list
        change woman preference preference colour with this.changePreferenceStyle(...);    // highlight man's number in woman's preference list

        this.update(3, {"%woman%": woman.name, "%man%": man.name});

        this.update(4, {"%woman%": woman.name})    // pseudocode line 4 is checking if, so no logic required
        if (woman has no match) {
            // then match
            <logic for line 5 in pseudocode>
            <remove red line between man and woman>
            <make woman's preference letter in man's list green>
            <make man's preference number in woman's list green>
            <add green line between man and woman to this.currentLines>
            this.update(5, {"%woman%": woman.name, "%man%": man.name});
        }
        ...
    }
}
```

## Canvas Features
#### Draw line between agents
Use `this.currentLines.push([<LHS agent name>, <RHS agent name>, <colour of line>])`
- Example: `this.currentLines.push([man["name"].substring(3), woman["name"].substring(5), "green"]);`
- The colour is defined in `drawLine` in the `CanvasService`.
- Currently the only defined colours are "green" and "red".

#### Change colour of preference
Use `this.changePreferenceStyle(<which preference you want to change - group1 or group2>, <name of whose preference list to change>, <which position to change colour>, <colour of preference>)`