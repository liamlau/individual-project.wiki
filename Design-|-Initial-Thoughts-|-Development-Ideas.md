### Framework
- I'd really like to use Angular as a web framework
  - I've got a bit of experience in it, and I've wanted to learn it properly for a while now
  - So, with that I'll be programming in HTML/SCSS/TypeScript
  - I'll do the animations with a JavaScript library I'm a bit familiar with (can send you more details if you'd like)

Below is to detail my ideas on how to create features similar to those in visualgo.net

### Algorithm is displayed:
- I will have to type the code out in the HTML for each different algorithm

### Line being executed is highlighted
- Don't do this properly
  - Instead, execute the whole algorithm and save the flow as a list I can then "walk" through afterwards
- In the code, I could "log" the flow of the algorithm
- So, for each line, add the appropriate line number to a list
- Then, have each line in HTML have an id linking to the corresponding line in the algorithm
- Then, loop through the list, changing the colour of the corresponding lime in order

### Delay between lines
- Sleep the thread that's handling changing the colour of the corresponding lines
- I'll have to put a sleep in between each loop of the flow list

### Educational message displayed for specific lines
- I can have a map from each line number to a description
- Then, every time that line is highlighted, display the message

### Educational message has real-time variables from algorithm
- Every time I log the flow of the algorithm, I'll need to save every variable
  - I can do this with a map
- Then, I'll pass that map to a function that replaces the placeholder text in a string I set up manually
  - I'll have to do this differently for every algorithm I implement

### Speed slider:
- This would just be changing the delay number between lines
- In Angular we can do 2 way binding with a slider, just like this to get the same effect

### Pausing:
- When I hit the pause button
  - Save the line number
  - Stop "playback"
    - I can do this through having the main loop "break;" out whenever a Boolean is true

### Rewind:
- Because I'll just be using a list that represents the flow of the algorithm, in theory I'll be able to just index the list backwards to rewind
  - Still to test theory

### Step through algorithm:
- Same idea as rewind

### Animations:
- With the system I have right now, I can run animations after each line, when I "playback" the algorithm
- I'd just need to make this "generic" enough for each algorithm so it's not a nightmare to implement more!
- I'll be using anime.js for this (I think)
  - I have some experience with it, and it's really fun and easy to use
  - If I have problems with it, I'm happy to change to something else :D
- This is the bulk of the project though, I need to make it smooth, and look nice!

It'll take a while to do justice to my ideas