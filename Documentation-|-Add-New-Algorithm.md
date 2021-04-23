This wiki page documents the process of adding a new algorithm to the app.

## 1. Identify the algorithm you want to add
- For example: Stable Marriage (Men - Women) using the Extended Gale Shapley Stable Matching algorithm

## 2. Create a folder under src/app/algorithm-page/algorithms/algorithm-services with the id of your algorithm
- So, I will create a folder called "smp-man-egs" (**S**table **M**arriage **P**roblem, **Man**-oriented, using the **E**xtended **G**ale **S**hapley algorithm)

## 3. Open a terminal/console/command prompt of your choosing and navigate to that folder
- From project root, the command should be: `cd src/app/algorithm-page/algorithms/<name of your algorithm folder>`

## 4. Generate an Angular service for handling the code of your algorithm
- To do this, while in the folder you created, following **Step 3**, type into the console: `ng g service <name of the service>`
- So I would use the command `ng g service EgsStableMarriage` and Angular will create a service called `egs-stable-marriage.service.ts` for me (as well as a .spec.ts - which is for testing)
  - ng (stands for a**ng**ular)
  - g (stands for **generate**)
  - service (if you have no background in Angular, you can think of a service as a class that passes information/data to other classes)

## 5. Go into <name of your service>.service.ts and make it `extends MatchingAlgorithm`
- So, I would add `extends MatchingAlgorithm` to the class signature (on line 6 by default)
- Do this if you want to create an algorithm from scratch, but extend from Extended Gale-Shapley if you want to use that algorithm, etc.
- Doing so will require you to implement match(), an abstract class that should result in a stable matching and all of the side effects for the playback to run
- You will have to either call super() in the constructor, or remove it

## 6. Implement your matching algorithm in match()
- There are quite a number of side effects to consider, however I go through all of it in the [Algorithm Implementation Guide](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Implementation)

## 7. Open algorithm-retrieval.service.ts and add a new JSON object to `mapOfAvailableAlgorithms`
- There is a commented out template of a element in this data structure on line 8
- You can use the [Algorithm Retrieval Service Guide](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Implementation) for help and details on how to do this properly (and what everything does)

## 8. Add an entry to `pluralMap` in `algorithm-retrieval.service.ts`
- This is so the program knows what the plural for your agent name is (man --> men, resident --> residents)
- This could be reworked to use the Pluralize library, however the easy, lightweight version is just to trust the developer to put the plural in
- So, I would add ["Man", "Men"] and ["Woman", "Women"] to pluralMap if it wasn't there already
- Once you've done that you need to put the HTML in for the algorithm to show up on the Home Page

## 9. Inject your algorithm service into the constructor of `algorithm-retrieval.service.ts`
- You can follow the format of the currently injected services
- Should be of the form:
- `public <service variable name>: <name of algorithm service>`
- You'll also need to import it into the `AlgorithmRetrieval` service, but an IDE like VS Code will help you with this

## 10. Done!
- Your algorithm should work now if it returns and logs the appropriate information for the canvas!