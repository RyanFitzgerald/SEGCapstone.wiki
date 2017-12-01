## Overview

The system currently is optimized to run on Heroku. Each environment has a seperate Heroku instance associated with it as well as a separate database from MLab. 

To see more information about deploying on Heroku, [click here](https://devcenter.heroku.com/articles/getting-started-with-nodejs).

To see more information about MLab, [click here](http://docs.mlab.com/).

## Setup

### MLab Setup

Before deploying, you must have an MLab database up and running. Alternatively, you can run MongoDB locally if the setup is just local development.

Once you find the current running MLab database or create a new one following the quick start guide linked above, simply navigate to the `variables.env` file and replace `DATABASE=` with the credentials. It will look something like `DATABASE=mongodb://<dbuser>:<dbpassword>@ds012345.mlab.com:56789/mydb`. This will be slightly different if running from your local computer instead. Please note, the `DATABASE_TEST` field in `variables.env.example` should NOT be your production database this gets wiped every time tests are run.

### Heroku Setup

To work with Heroku, you need to first setup a Heroku instance. Once that's done, you must copy all the variables in `variables.env` to Heroku but switching out the necessary ones for production (i.e. `DATABASE` to the production database). To do this, navigate to the app, then to `Settings` and complete this under `Config Variables`. Once this is complete, you're ready to deploy!

## Deployment Procedure