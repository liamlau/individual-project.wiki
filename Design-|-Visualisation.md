In order to visualise each matching algorithm properly I need to first think about all of the relevant information that needs to be displayed to a learner.

#### Important Information
- Algorithm
- Execution Trace
- Free Agents
- Preferences (both sides)
- Matchings

<hr>

Below are my different ideas for displaying this information to a user:

#### Visualisation Ideas

- Represent agents as circles
- Lines between agents means they are matched
- Display preferences next to circles
- Different colours to represent different states

- To show an agent is selected:
  - **Outline agent circle green**

- To show interaction between agents (no match - maybe about to propose):
  - **Have a red line between the two agents**

- To show a match between agents:
  - **Have a green line between the two agents**
  - **Colour each other in each other's preference list green**

For Hospitals/Residents, the capacity of each hospital needs to be shown too, so this can be shown in brackets (3) and change to green when the hospital has full capacity (black otherwise).

The other important information to show can just be static around the page.

An example of this (from wireframe) can be seen below).

![image](https://user-images.githubusercontent.com/3074923/115429541-69462500-a1fb-11eb-811e-88b1a69e13fd.png)
