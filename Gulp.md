# Gulp

Gulp is used for both development and deployment.

The default Gulp task:

    gulp

will run the developer environment.

It will compiled all the **SCSS** files, run **bower install** in all the necessary folders, then launch Browser-Sync. Browser-Sync is used to aid the developer so they don't have to keep refreshing the page, it will automatically refresh the page when it detects a change in front-end files (js, css, html).

Nodemon is also run so that any Node file changes (Express server) will also restart the server.

**NOTE**: Nodemon is still running in prod! This is bad and should be removed eventually.
