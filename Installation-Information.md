I'm making this app with Angular, so if you want to run the app, you need to install a few things:
- A code editor (I recommend [VS Code](https://code.visualstudio.com/))
- [npm](https://nodejs.org/en/download/) (Node Package Manager): this is for installing Angular, and other required Node (JS) packages. **Note: for non Windows/Mac users, you will have to install this another way (will add instructions later)**

Once you have done that, ensure npm works by opening up a command prompt console, and typing in `npm -v`. If installed correctly, a version number should be displayed.

From here, you can use npm to install Angular. In the same console, type in: `npm install -g @angular/cli`.

Once that's done, you'll have installed Angular and its CLI! Now, all you need to do, is clone this repo, open a command prompt inside that folder, type in `npm install` (this is to download all necessary node_modules for the Angular app), and once that's done, type `ng serve`.

If this worked, you should have a message telling you to go to [localhost:4200](http://localhost:4200), as the Angular command line has spun up a web server to run the web app on. Navigate to that local port, and hopefully you should see our in-development web app!