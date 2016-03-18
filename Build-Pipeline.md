# Summary of our Build Pipeline
In our pipeline setup, whenever a developer creates a pull request on GitHub for their feature branch to be merged with the develop branch, Heroku will automatically create an instance of your feature branch which is made possible by their **review apps** feature. These review apps are on the free tier and act like any ordinary apps, however they will automatically be deleted when the pull request is accepted and merged or closed. CodeShip will automatically run build tests on their pull request and post a status on the GitHub pull request page. And, whenever commits to the **develop** branch occur, the corresponding Heroku app will be updated with the latest commit.

## Instructions for Developers
1. Do a pull request
2. CodeShip build status will be shown on pull request page
3. Review app on Heroku will be automatically created for testing and debugging purposes with other developers
* Link to review app will be shown on pull request page
4. After thorough testing of request, code is merged
5. Review app is automatically closed


# What is Continuous Integration?
Following the Git Workflow, there will be individual developer **_feature_** branches, the _**develop**_ branch, and the _**master**_ branch. Ideally, the feature branches should be tested thoroughly for any bugs. Then, when a pull request is created by the developer, a Continuous Integration service such as CodeShip will pull that code, install the node dependency modules and perform the types you have developed. Then, it will show a build success or failure in CodeShip, within the GitHub pull request page for that branch and send Slack notifications if you set that up. So, continuous integration is for making sure that code from the feature branches do not break the production code. It is simply a fail-safe protocol to ensure that code is properly tested before it is merged into code that is seen by the customers.

## Which Continuous Integration service should I choose?
### CodeShip vs Travis CI vs Circle CI
Read all about them here:
* http://stackshare.io/stackups/travis-ci-vs-codeship-vs-circleci
* https://strongloop.com/strongblog/node-js-travis-circle-codeship-compare/
* https://medium.com/@ffarooq00/travis-ci-vs-codeship-d5e3cd18228a#.1mlhytur7

Personally, we went with CodeShip even though the free version only includes 100 builds for private projects. However, I social engineered the support staff and received a free month of unlimited builds
CodeShip will run setup tasks such as `npm install` to make sure it downloads all of your dependencies.


# What is Continuous Deployment?
In the Git Workflow, branches are not frequently merged with the master branch. However, whenever they occur, companies would like for those updates to be immediately hosted live on their websites. This is where Continuous Deployment comes in. Services such as CodeShip will automatically upload the latest commit in your master branch, for example, to your Heroku instance, AWS server, etc. As a result, there will be real-time changes to your hosted app as soon as the commits occur. This saves time for the developer and automates the process of having to manually pulling the code and running the updated app.

* Remember to set the **NPM_CONFIG_PRODUCTION** on Heroku to **false** in order to download the devdependencies in your package.json file.


# Heroku Pipeline
Heroku has a feature called "Pipeline" where they separate the development, staging and production apps. This allows you to have 3 different apps hosted on Heroku for purposes of separating which app is tested by developers and which one goes out live to customers. The setup is as simple as creating an app on Heroku, instead create a pipeline.

# What is Minification?
Minification is the process where Javascript and CSS files are merged all into one file (concatenation) and all the white spaces are removed (uglified). In addition, parameters names may be shortened in order to minimize the number of characters and obfuscate the source code (mangle).
The purpose of doing this is make your webpage load faster by having visitors download fewer Javascript and CSS files.

## Concatenation and Uglify
To automate the process of minification, we use Gulp.
In branch **RBF-149**'s **gulpfile.js** in the root directory, there are 4 gulp tasks that concatenates the minified library files in each of the app's pages (app, auth, checkin, vip). Then, in the **index.html** in each of the app's pages, there will be a single script include. e.g. `<script src="dist/dist.js"></script>` for all the minified files as opposed to a bunch of includes.

* One thing to note is that concatenation of JS files needs to occur in the order in the index.html files. As a result, I assigned variables containing paths to each of the minified files.

Entering **gulp setup** into the terminal will automatically concatenate these minified files.

### Links for Minications
* https://medium.com/@dickeyxxx/best-practices-for-building-angular-js-apps-266c1a4a6917#.8gz9nf3fs
* http://codehangar.io/concatenate-and-minify-javascript-with-gulp/
* http://stackoverflow.com/questions/28048029/running-a-command-with-gulp-to-start-node-js-server
* https://scotch.io/tutorials/automate-your-tasks-easily-with-gulp-js
* http://ericlbarnes.com/2014/09/19/setting-gulp-bower-bootstrap-sass-fontawesome/
* http://andy-carter.com/blog/a-beginners-guide-to-package-manager-bower-and-using-gulp-to-manage-components

## Angular Dependency Injection
Depending on how the code was developed, Angular Dependency Injection may be needed.
Read about this under the header, **A Note on Minification** (https://docs.angularjs.org/tutorial/step_05).
There modules (gulp-ngAnnotate) that help automate this process.

### Links for Dependency Injections
* https://scotch.io/tutorials/declaring-angularjs-modules-for-minification
* http://timothymartin.azurewebsites.net/angularjs-and-minification/

# Todo for future development
* Automate minification of non-library Javascript files and inclusion in index.html files.