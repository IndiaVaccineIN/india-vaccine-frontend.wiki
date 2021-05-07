# Getting started
## 1. Environment installation and setup
Development kits: 
* Node: v10+ 
* NPM: v6+
Download: https://nodejs.org/en/download/ 

For Project SCM : 

Install git-scm for window based machine and for Unix based machine, use git cli. 

Link:  https://git-scm.com/downloads

IDE:  

Visual Code(recommend) 

Download from [HERE](https://code.visualstudio.com/download)

Browser tools: (with fidelity support)

* Chrome developer tool 
* Mozilla developer tool

Documentation: 

|Technology | Documentation link |
|---------------|-----------|
Nextjs  |  https://nextjs.org/docs
ReactJs | https://reactjs.org/docs/getting-started.html 


## 2.  Project setup and running at local environment

Post Installation/setup of environment configuration, request you to clone following Git repo to your local machine

>GIT Repo : https://github.com/IndiaVaccineIN/india-vaccine-frontend.git 

Git command in terminal: 
``` git clone https://github.com/IndiaVaccineIN/india-vaccine-frontend.git ```

The frontend application is built with NextJS and can be locally spun up using the following command

*  Make sure the dependencies are installed
```npm install```

* Run the application in development mode
```npm run dev```

>The application will be running at http://localhost:3000


## 3. Contribution Guidelines

Developers looking to contribute to the project can start by filtering for good-first-issues tags from issues tracker.

It is requested that developers **MUST** assign themselves the issue that they wish to work. To avoid any confusion with task allocation. 

### a. Branch naming convention

Currently Git repo contains `master` and `dev` branch. 

The master branch contains the production-ready code that is ready to be deployed. 

>NOTE: To keep sanity in check,  master branch will be managed by authorized members, who will be working on the release/deployment process.

For contributors, we have a `dev` branch with the latest features and fixes.  We request you to create a new branch for the Issue you are working on from the `dev` branch.
 
New branch name must follow following format: ***issue-{issue_number}-{relative-subject}***

Example: 
If you are working on issue number 10 which requires to work on login page sign up button UI changes. 
Then new branch name should be " issue-10-update-sign-up-btn-login-page "

### b. Coding Guidelines

It is always recommended to follow good practices and standards while coding to achieve better code readability and to enhance the chance of comprehensive structure when working in this collaborative environment. 

Few helpful link: 

Javascript(reactjs, nextjs)
* https://developer.mozilla.org/en-US/docs/MDN/Guidelines/Code_guidelines/JavaScript
* https://www.w3.org/wiki/JavaScript_best_practices 

CSS/Sass/Scss
* https://nextjs.org/learn/basics/assets-metadata-css/styling-tips

### c. Commit rules: Use conventional way

Branch commit message/s provides overview for the changes in current branch. So Using conventional commit rules provides a clear, precise and comprehensive gist of work done to other collaborators/contributors. It also helps to manage changelog and sanity in check.

In general, the pattern mostly looks like this:

```<type>(<scope>?): <subject> ```

**type**: Types of commit messages:
* **build** : Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
* **ci**: Changes to CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs,vercel)
* **docs**: Documentation only changes
* **feat**: A new feature
* **fix**: A bug fix
* **perf**: A code change that improves performance
* **refactor**: A code change that neither fixes a bug nor adds a feature
* **revert**: commit point is revert to previous branch commit 
* **style**: Changes related to styles, design or which do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **test**: Adding missing tests or correcting existing tests

**Scope**: The candidates for scope depend on the project and the technologies being used. Here we can use the issue number we are working on. Eg:  `issue-10`

**Subject**: The subject contains a succinct description of the change:
* use the imperative, present tense: “change” not “changed” nor “changes” 
* don’t capitalize the first letter
* no dot/period (.) at the end

Real world example can look like this:

 ```git commit -m “feat(issue-10): add comment section"```

> To know more follow up this link: https://www.conventionalcommits.org/en/v1.0.0/

### d. Commit Review Process

Once commit is pushed to GitHub, it is requested you to raise pull-request in github, where keeping the base branch as `dev` branch.

Other members will review by assigning themselves as reviewer to Pull requests. Once code review is done, we will merge the requested branch with the dev branch.


## 4. Deployment and release management [TBD]
It will be taken care by core members of the repo.
connect with @preetjdp @harsha  for any further details. 

## 5. Useful Links
* Github repo: https://github.com/IndiaVaccineIN/india-vaccine-frontend 
* Issue tracker : https://github.com/IndiaVaccineIN/india-vaccine-frontend/projects/1
* Cowin Arch details : https://github.com/cowinapi/developer.cowin/blob/ace0cfa7b8e18b0c56d72c4b65c9f19e2198be4f/CoWIN_RegAppointment_API_Spec_V2.pdf
* Figma design document:  https://www.figma.com/file/ifevQqQqavhzo6U56oV6Zg/Vaccinate-India?node-id=0%3A1
* Search API : http://indiavaccine.ofpiyu.sh/docs/#/CVC/Search