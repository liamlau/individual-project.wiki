This is an Angular service that stores the information of all implemented algorithms. It also stores the application-wide "memory" of what the currentAlgorithm is, and how many group1 and group2 agents should be rendered to the user.

Below is a representation of an algorithm in code:
<br><br>
![image](https://user-images.githubusercontent.com/3074923/115432505-597c1000-a1fe-11eb-8ebb-ff9e64c4df47.png)
<br><br>

So, here, the problem: `smp-man-gs` is being represented by an object with the attributes, `id`, `name`, `orientation`, `equalGroups`, `service`, `description`, `helpTextMap` and `code`.

I'll go through each of the attributes here:

### 