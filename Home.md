# Angular Template Project
### Download and install `nvm-windows`
Full guide here: [Install NVM](https://github.com/tanyathompson/template-angular/wiki/Install-NVM)
Quick download link: https://github.com/coreybutler/nvm-windows/releases
### Install a version of Node.js
Run `nvm install` and choose a version, I recommend `lts`: `nvm install lts`  
Once installed, run `nvm use` on the version you installed; `nvm use lts`  
Note: Should now come with npm but if it doesn't, [instructions for npm here](https://docs.npmjs.com/about-npm-versions)
### Install Angular CLI
[Angular CLI](https://angular.dev/installation)
`npm install -g @angular/cli`
Note: you may have to re-run this the first time you switch to another version of node with `nvm use`
### Create new Angular app
In an existing repository: https://stackoverflow.com/questions/41190144/angular-cli-for-existing-github-project  
`ng new <project-name> --directory .`
```
Which stylesheet system would you like to use?
 Sass (SCSS)     [ https://sass-lang.com/documentation/syntax#scss                ]
Do you want to enable Server-Side Rendering (SSR) and Static Site Generation (SSG/Prerendering)? (y/N)
 n for private stuff you aren't hosting anywhere, y for something you want to host
Which AI tools do you want to configure with Angular best practices? https://angular.dev/ai/develop-with-ai
 None
```
Should generate something like this  
<img width="387" height="426" alt="image" src="https://github.com/user-attachments/assets/46e1cec0-b40d-4db2-b47d-7eda83f1cff6" />  
Once done, commit and push/publish to the repository  
<img width="317" height="266" alt="image" src="https://github.com/user-attachments/assets/bba470a9-cf92-48c7-b3f6-5aa702ddd141" />  
<img width="637" height="159" alt="image" src="https://github.com/user-attachments/assets/00385028-c600-42b0-8cc2-522ac127df7e" />

### Add Branch Protection Rules
Once you've initialized the project on `main`, I recommend setting up branch protection rules for `main`  
[GitHub Setup](https://github.com/tanyathompson/template-angular/wiki/GitHub-setup)  

### Run the app
At this point, you should be able to run the app locally using `ng serve` and going to `http://localhost:4200/` (or wherever it tells you)  
Should look something like this:  
<img alt="image" src="https://github.com/user-attachments/assets/9d17e525-54a7-4cf8-b2b5-23f663302c7b" />
