## Algorithm Execution

The Execution service was designed to polymorphically call algorithms to adhere to the Open/Closed principle (from SOLID principles). This was possible as the algorithms were made to be in the form:
<br><br>
<img src="https://user-images.githubusercontent.com/3074923/115838727-e34ff700-a411-11eb-9a11-63d007eba2b8.png" width=600>
<br><br>
Each algorithm is of the type `MatchingAlgorithm` (as they extend from it), so we can call the abstract method `run()` and expect to get the same result for all algorithms/problems - an Object of type `AlgorithmData`; i.e. all of the data required to render an animation.

## Description Generation