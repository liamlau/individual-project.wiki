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

## Important Links:

I'd recommend going through every file in the wiki if you're wanting to add to the application, but here's some really important stuff.

#### User Guide
To see all of the features of the app, have a look at the [User Guide](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-User-Guide).

#### Codebase
To get an idea of the code, I recommend starting with Documentation/Code in the sidebar and working through every file in order to see what everything does. If you don't want to go through everything, glancing at [src](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Code-%7C-src) is useful for understanding the app!

#### Respective Service Pages
- [Algorithm Retrieval](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Retrieval)
- [Execution](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Execution-Service)
- [Playback](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Playback-Service)
- [Canvas](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Canvas-Service)

#### Algorithm Superclass Documentation
- [MatchingAlgorithm](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Matching-Algorithm-Implementations-%7C-Matching-Algorithm-ts)

#### Adding Problems
To add problems, you'll need to create a new service that implements MatchingAlgorithm. The process is outlined in [How to Implement a New Problem](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Add-New-Algorithm).

#### Continuous Integration
Explains how the CI system was set up for this project. Linked [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Continuous-Integration).
