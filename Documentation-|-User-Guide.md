This is the user guide for the algmatch web application! Here you can find information on all of the different facets of the app and what they do.

There are two main sections to the application, the home page, and the algorithm page!

## Home Page
The splash page for the application. Here you can find general information about what this is!

### Home Content
![image](https://user-images.githubusercontent.com/3074923/115219054-0e2f0800-a0ff-11eb-9cca-ca241a727a4e.png)

### About Content
![image](https://user-images.githubusercontent.com/3074923/115219151-21da6e80-a0ff-11eb-816d-eccb1c84db06.png)

### Algorithm Content
Here you can pick a problem to see an animation for! Currently, there are 3 implemented problems, however more might be implemented in the future! Here are the current options:
- Stable Marriage Problem (Gale-Shapley)
- Stable Marriage Problem (Extended Gale-Shapley)
- Hospitals/Residents Problem (Extended Gale-Shapley)

If you're unsure what to pick, go for the Gale-Shapley version of the Stable Marriage Problem with 5 men and women! From there, head down to the "Algorithm Page" section of the user guide to see everything you can do in the algorithm page.
![image](https://user-images.githubusercontent.com/3074923/115219187-2acb4000-a0ff-11eb-960e-1b82174c58d0.png)

### Feedback Content
![image](https://user-images.githubusercontent.com/3074923/115219218-33237b00-a0ff-11eb-91d2-707343f4643b.png)

## Algorithm Page
Here are screenshots of the algorithm page. They're labelled so if there's anything you're not sure about, have a look at the corresponding heading here!

![Frame 6](https://user-images.githubusercontent.com/3074923/115220011-fa37d600-a0ff-11eb-87f2-32f31e98e20e.png)
![Frame 7](https://user-images.githubusercontent.com/3074923/115220059-091e8880-a100-11eb-8ca2-5e7dd9daed68.png)

### A - Step-by-step Explanation
This tells you what's going on step by step. It'll change as you play and step through the algorithm, even telling you the values of variables inside the algorithm. Try slowly stepping through the algorithm and seeing it change accordingly!

### B - Free Agents
This will tell you what agents on the left hand side still don't have a match. It's just a textual representation of looking at each of the agents on the left and seeing which ones don't have lines coming from them.

### C - Pseudocode
Here, you can see which line is currently being executed at the algorithm step you're on. Play or scrub through the animation and watch the highlight change to different lines!

### D - Execution Log
This is a log of the step-by-step explanation up to the step you're currently on. It's the exact same, but just lets you see all of the explanations that have been shown to your already.

### E - Preference List
These are the preferences of each agent: so, how much they prefer a member of the other group. The leftmost agents on the preference list are the most preferred, whereas the rightmost are the ones that agent doesn't like very much! This changes according to which matches are still available, currently happening, or have already happened! Play the algorithm fast and watch the preferences change!

### F - Match between Agents
These lines tell you there's either a match between these two agents (green line) or if the line is red, that the agent on the left is considering proposing to the agent on the right!

### G - Agent
An agent is just a member of the matching group, so for men and women, each man or woman is an agent. As part of this animation, we're representing them as circles so you can easily see what's going on.

### H - Playback Controls
With the playback controls you can:
- Go to the start
- Step backwards one step
- Play the animation
- Go forwards one step
- Go to the end
- Scrub using the step slider
- Change the speed of execution using the speed slider

### I - Generate New Random Preferences
This button does what it says on the tin! It'll change out all of the preferences you currently have for new ones.

### J - Edit Preferences
Using this, you can change the preferences you see on screen to whatever you want (within matching algorithm rules!) You could use this to better understand certain concepts!
<br><br>
![image](https://user-images.githubusercontent.com/3074923/115865465-43559600-a430-11eb-8bd4-9d7242ce0026.png)
<br><br>

New preferences have to be in the form `<man/woman number>: <preferences separated by commas>`, for example:
```
1: A, B, D, E, C
```
When changing the number of agents, the preferences will automatically change to be valid!

When done, click `Generate!` and your new preferences will update the animation!

### K - Only Show Relevant Preferences
This will hide all preferences that aren't the ones currently being processed. Try playing the animation and then toggling this button to see how it works!

### L - Animation Guide
This will just show what the different colours, lines and highlights mean in graphical form.

### M - Tutorial
Clicking this will start a short tutorial on the different sections of the app! To close the tutorial, just click the "x" and to continue with the tutorial, click on the ">" that's where the "?" tutorial button was!