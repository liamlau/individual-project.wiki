## Algorithm Execution

The Execution service was designed to polymorphically call algorithms to adhere to the Open/Closed principle (from SOLID principles). This was possible as the algorithms were made to be in the form:
<br><br>
<img src="https://user-images.githubusercontent.com/3074923/115838727-e34ff700-a411-11eb-9a11-63d007eba2b8.png" width=600>
<br><br>
Each algorithm is of the type `MatchingAlgorithm` (as they extend from it), so we can call the abstract method `run()` and expect to get the same result for all algorithms/problems - an Object of type `AlgorithmData`; i.e. all of the data required to render an animation.

In the service, this is done with the code:
```
  getExecutionFlow(algorithm: string, numberOfAgents: number, numberOfGroup2Agents: number = numberOfAgents, preferences: Map<String, Array<String>>): Object {
    this.initialise();
    let algorithmService: MatchingAlgorithm = this.algorithmRetrieval.mapOfAvailableAlgorithms.get(algorithm).service;
    this.commandMap = this.algorithmRetrieval.mapOfAvailableAlgorithms.get(algorithm).helpTextMap;

    let commandList: AlgorithmData = algorithmService.run(numberOfAgents, numberOfGroup2Agents, preferences);

    commandList.descriptions = this.generateDescriptions(commandList);

    return commandList;
  }
```
Description generation is described below.

## Description Generation
Here, stepVariables are replaced with pre-defined strings in order to populate descriptions. As explained [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Retrieval#helptextmap):

For the string:
```
While there is still a man without a match, select the first one (%man%)
```
May be displayed to the user as:
```
While there is still a man without a match, select the first one (man5)
```
Where `%man%` is substituted for `man5`.

To do this, there are a couple systems at work: first is the logging of `Steps` ([Algorithm Implementation Guide](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Implementation)) and the second is the [`ExecutionService`](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Execution-Service).

For step logging, each step keeps a track of the variables to be displayed to the user at this step, for example, a step may be logged as:
```
this.update(3, {"%man%": currentMan.name})
```
The `update` function then takes the second parameter and puts it into `stepVariables`.

Then, the `ExecutionService` takes `stepVariables` and uses (with the function `generateDescriptions`) it to substitute %man% with currentMan.name in the description.

A string find and replace function is used to find any occurrence of %<word>% and replace it with the corresponding word. The methods `generateDescriptions` and `generateMessage` do this.