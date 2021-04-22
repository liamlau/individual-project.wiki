This is an Angular service that stores the information of all implemented algorithms. It also stores the application-wide "memory" of what the currentAlgorithm is, and how many group1 and group2 agents should be rendered to the user.

# Instance Variables
#### `currentAlgorithm: Algorithm`
The global memory of what algorithm has been selected by the user.

#### `numberOfGroup1Agents: number`
As described, the number of group1 agents to be shown in the animation. Assigned by the user from the AlgorithmContent page form.

#### `numberOfGroup2Agents: number`
As described, the number of group2 agents to be shown in the animation. Assigned by the user from the AlgorithmContent page form.

#### `mapOfAvailableAlgorithms: Map<String, Algorithm>`
Storage of all available matching problems. Explained below in Section "Problem Visualisation"

#### `pluralMap: Map<string, string>`
Keeps track of plurals for agent names to ensure correct grammar :)
```
  pluralMap: Map<string, string> = new Map([
    ["Man", "Men"],
    ...
  ]);
```
Add a plural here if you're adding a new type of agent!

# Methods

#### `constructor(...)`
The services for all currently implemented problems are injected here so they can be referred to in `mapOfAvailableAlgorithms`.

#### `getListOfAvailableAlgorithms(): Array<Algorithm>`
Getter: gets and returns a list of problems from the `mapOfAvailableAlgorithms` map.

# Problem Visualisation

Below is a representation of a problem in code:
<br><br>
![image](https://user-images.githubusercontent.com/3074923/115432505-597c1000-a1fe-11eb-8ebb-ff9e64c4df47.png)
<br><br>

So, here, the problem: `smp-man-gs` is being represented by an object with the attributes, `id`, `name`, `orientation`, `equalGroups`, `service`, `description`, `helpTextMap` and `code`. This object is of custom type `Algorithm`.

I'll go through each of the attributes of `Algorithm` here:

### `id`
This is a `string` for referring to this problem: you may think, what's the point in having the id when the key for the dictionary is the same? But if we're referring to the object nameless - i.e. if it gets passed in from somewhere it's easier to have the `id` as as specific attribute to easily reference it!

### `name`
This is the `string` that will be shown to the user: whenever the name of the problem comes up, this will be displayed.

### `orientation`
This is a `Array<string>` (array of strings) for keeping a note of the two groups this problem concerns. This is what is displayed to the user, with the first element being used to say which orientation a problem is. I.e. for the array `["Man", "Woman"]`, the problem will be "man-oriented".

### `equalGroups`
This is a `boolean` used as a flag in `edit-preferences-dialog.component.ts` denoting if it's okay for the number of agents to be different. For example, for the Stable Marriage Problem (GS) it's **not** okay for the men and women to be of different size (in this implementation), so `equalGroups` is what `edit preferences` uses to make sure it uses the correct code.

### `service`
This is the link to the service that executes the algorithm linking to a problem. In the constructor for the `AlgorithmRetrieval` service, we have to use dependency injection to inject the services for all of the implemented algorithms. This injection (for the currently implemented services) is shown below.
<br><br>
![image](https://user-images.githubusercontent.com/3074923/115434418-92b57f80-a200-11eb-8927-c4f1bd87da34.png)
<br><br>
You'll also need to import the service at the top of the file.
<br><br>
![image](https://user-images.githubusercontent.com/3074923/115434807-06578c80-a201-11eb-8511-0761501e9998.png)
<br><br>
By doing this, we are linking this problem to an algorithm implementation, and using the `ExecutionService`, explained [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Execution-Service), we can execute an algorithm and get an animation object (`commands array`) to be used in the `PlaybackService`, explained [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Playback-Service).

### `description`
A `string` of what the user will see for a description of this problem. It's displayed in the algorithm card on the algorithm content page (Home Page).
<br><br>
<img src="https://user-images.githubusercontent.com/3074923/115435052-5a627100-a201-11eb-9776-1bd59ffbe037.png" width=600>
<br><br>

### `helpTextMap`
This is a `number: string` mapping, where the `number` represents a pseudocode line number, and the helpTextMap is a description of that text in words, as opposed to pseudocode.

An interesting thing with this however, the feature to substitute variables into these descriptions has been implemented: for example, the string:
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

### `code`
This is an `Array<string>` (array of strings) used to store the pseudocode for a problem. I wasn't sure how to best store the pseudocode for each problem, but this seems like the best method of the ones tested (I tried storing as separate components, in HTML (pre tag)). Having the code here lets everything problem related be in the one place.

Each pseudocode line is just another entry in the array, with tabs represented with `\t`, so the lines:
```
while some man m is free, do:
    w = next most preferred woman on m's list;
```
would be represented as:
```
code: [
    "while some man m is free, do:",
    "\tw = next most preferred woman on m's list;"
]
```
This is then rendered with the Angular template code:
```
<div *ngFor="let line of this.algService.currentAlgorithm.code; let i = index" id="line{{i+1}}">
    <li>
        {{ line }}
    </li>
</div>
```
resulting in the end result of:

<img src="https://user-images.githubusercontent.com/3074923/115437290-e8d7f200-a203-11eb-9e06-eba48d20844c.png" width=600>