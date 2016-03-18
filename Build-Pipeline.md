# What is Continuous Integration?
Following the Git Workflow, there will be individual developer **_feature_** branches, the _**develop**_ branch, and the _**master**_ branch. In our pipeline setup, whenever a developer 

## CodeShip vs Travis CI vs Circle CI
Read all about them here:
* http://stackshare.io/stackups/travis-ci-vs-codeship-vs-circleci
* https://strongloop.com/strongblog/node-js-travis-circle-codeship-compare/
* https://medium.com/@ffarooq00/travis-ci-vs-codeship-d5e3cd18228a#.1mlhytur7

Personally, we went with CodeShip even though the free version only includes 100 builds for private projects. However, I social engineered the support staff and received a free month of unlimited builds
CodeShip will run setup tasks such as `npm install` to make sure it downloads all of your dependencies.


# What is Continuous Deployment?
* Remember to set the **NPM_CONFIG_PRODUCTION** on Heroku to **false** in order to download the devdependencies in your package.json file.

# Minification
## Concatenation and Uglify