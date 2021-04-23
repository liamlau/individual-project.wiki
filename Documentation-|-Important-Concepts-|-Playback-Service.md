With an array of `Steps` - the `commands` array (explained [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Implementation)), the `Playback` service keeps a global `stepCounter` in order to index the `commands` array at a certain point, mirroring looking at a certain time step in the algorithm.

For example, for the `commands` array:
```
commands = [
    Step({
        lineNumber: 1,
        ...
    }),
    Step({
        lineNumber: 2,
        ...
    }),
]
```
a stepCounter is kept, starting at 0. So, when the stepCounter is 0, the first element of the `commands` array is the 'currentCommand'. This allows us to step through the `commands` array by incrementing and decrementing.

To give the illusion of the execution of commands, a `delay` is introduced in-between any increments of the stepCounter when playing. In addition to this, Canvas and Pseudocode actions are done whenever the stepCounter changes, i.e. on stepCounter change:
- The canvas is redrawn with new information (a new Step)
- A new pseudocode line is highlighted
- The old pseudocode line highlighting is cleared