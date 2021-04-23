Deployment of this application was done via GitHub Pages. GitHub offers a free service to host projects directly from a GitHub repository. For this project, this is done by first changing the compile path of builds in angular.json to docs/, then compiling the application for production with the Angular CLI command:
```
npm run deploy
```
which resolves through package.json to:
```
ng build --prod --baseHref="https://liamlau.github.io/individual-project\\
```
This command generates binaries of the application inside the docs/ folder which can then be pushed to GitHub and referenced in the project settings. In the settings, GitHub pages was configured to build the website from the docs/ folder in the master branch and publish to the link:

https://liamlau.github.io/individual-project/