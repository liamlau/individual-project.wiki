This wiki page documents the process of adding a new algorithm to the app.

### 1. Identify the algorithm you want to add
- For example: Stable Marriage (Men - Women) using the Extended Gale Shapley Stable Matching algorithm

### 2. Create a folder under src/app/algorithm-page/algorithms with the id of your algorithm
- So, I will create a folder called "smp-man-egs" (**S**table **M**arriage **P**roblem, **Man**-oriented, using the **E**xtended **G**ale **S**hapley algorithm)

### 3. Open a terminal/console/command prompt of your choosing and navigate to that folder
- From project root, the command should be: `cd src/app/algorithm-page/algorithms/<name of your algorithm folder>`

### 4. Generate an Angular service for handling the code of your algorithm
- To do this, while in the folder you created, following **Step 3**, type into the console: `ng g service <name of the service>`
- So I would use the command `ng g service EgsStableMarriage` and Angular will create a service called `egs-stable-marriage.service.ts` for me (as well as a .spec.ts - which is for testing)
  - ng (stands for a**ng**ular)
  - g (stands for **generate**)
  - service (if you have no background in Angular, you can think of a service as a class that passes information/data to other classes)

### 5. Go into <name of your service>.service.ts and make it `extends MatchingAlgorithm`
- So, I would 