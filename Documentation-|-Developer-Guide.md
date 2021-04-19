To start as a developer, make sure you've installed Angular and can run the app by following the [Installation Instructions](https://github.com/liamlau/individual-project/wiki/Installation-Information).

## Getting Started
If you're not sure how to use Angular, I'd really recommend the tutorial on the [Angular website](https://angular.io/tutorial)! It should teach you all about components, services, dependency injection and how to tie it all together in a cool application!

Once you've done that, you should be able to understand all the code in this application!

## Application Structure
This application is made up of two main sections: the main page and algorithm page. You can see this structure with this diagram:
<br><br>
![image](https://user-images.githubusercontent.com/3074923/115224664-0ffbca00-a105-11eb-8500-ea9054314363.png)

Pages are displayed on the left, with services on the right.  The components that make up with Home and Algorithm pages are shown inside the corresponding boxes. Blue arrows denote page navigations, whereas black arrows denote service dependency injection.

If you want to know what any of the components do, go to their respective documentation page on the wiki and there will be a short description!

## Adding Algorithms
To add algorithms, you'll need to create a new service that implements MatchingAlgorithm. The process is outlined in [How to Implement a New Algorithm](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Add-New-Algorithm).

## FAQs
### How does playback work?
Each algorithm has a service that executes code to produce a list of commands used to animate that algorithm. This is produced by the implementation of a system to log the key variables at each pseudocode step. By doing this, every algorithm service produces a data structure called commands that is just an array of Steps: where a Step is everything you need to be able to render one frame of the animation. So, commands is everything you need to be able to animate a whole algorithm, from initialisation to getting the stable matchings. Below is the list of variables in Step:

#### lineNumber
An integer denoting the current line of pseudocode this command points to. This is used for highlighting lines of pseudocode as well as step-by-step explanations.

#### freeAgents
A string array storing the proposing agents without a match. This is shown to the user as part of the sidebar in the algorithm page.

#### stepVariables
A map used to link placeholders defined by a developer to variables.

#### group1CurrentPreferences
A <String, Array<String>> map of either group 1 or group 2's preference lists. These preferences are stored in the form:
```
1: [A, B, C, D, E], 2: [B, C, D, A, E], ...
```

#### group2CurrentPreferences
The same as group1CurrentPreferences, but for group2!

The CanvasService utilises these mappings to draw preferences.

#### currentlySelectedAgents
An array of all agents currently being processed at that particular time step of execution. For the Hospitals/Residents Problem, pushing 5 to currentlySelectedAgents will cause the CanvasService to draw a green border around resident5 - denoting this resident is currently selected as part of the algorithm.

#### currentLines An array of Array<string> of all lines to be drawn between agents at this time step. Lines are of the form: [LHS agent, RHS agent, colour of line]. So, when a green line is to be drawn between man3 and womanA, [3, A, "green"] would be added to currentLines.

#### algorithmSpecificData
This is an object designed to pass information to the canvas for matching algorithms with ``extra'' information, such as each hospital's capacity for the Hospitals/Residents algorithm. In this case, the capacities for each hospital are stored in a map:

```
  {A: 3, B: 3, C: 2, D: 2, E: 2}
```

The same highlighting technique is used here to denote a hospital has admitted its max capacity of residents. I.e. If hospitalA were to be matched with three residents, the value for the key A would be changed to {#53D26F3} as shown below:

```
  {A: {#53D26F3}, B: 3, C: 2, D: 2, E: 2}
```

#### relevantPreferences
This is an array that tells the CanvasService for which agents to draw their preferences for. This system works in a similar fashion to currentlySelectedAgent. Pushing 5 to the relevantPreferences array in the Hospitals/Residents Problem will cause resident5's preference to show even if the ``Only Show Relevant Preferences'' button is toggled.