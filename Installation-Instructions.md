# Introduction
This guide will guide you from start to finish on setting up the project on your local machine. This guide assumes that you have a basic understanding on the software that is being used.

# Database setup
1. Start up XAMP/MAMP to get access to your phpMyAdmin interface. 
2. Create a new database named `wtacademy` (if it doesn't exist yet).

# Backend setup
1. Make sure you're on the main branch in the `wt_backend` repo and pull the newest changes
2. Open the project in Eclipse
3. Press the green play button in the toolbar to startup the application

## For Mac users
Because the Mac uses different port numbers and passwords, its necessary to create environment variables so the backend knows what endpoint for the database and password to use. You only have to do this once to set everything up.

1. Navigate to `Run > Run Configurations...`
2. Click the `Environment` tab
3. Add the following two variables:

| Variable    | Value       |
| ----------- | ----------- |
| DB_PASSWORD | root        | 
| DB_PORT     | 8889        |

* Note that your password might be different depending on what your changed it to

# Frontend
If you haven't already, first install the Angular CLI tools. To check if the tools are installed, run `ng --version` in your terminal. If it doesn't show a version number, you have to install the tools by running the following command in your terminal `npm install -g @angular/cli`.

1. Make sure you're on the main branch in the `wt_frontend` repo and pull the newest changes
2. Open your terminal
3. Navigate to the `wt_frontend` repository
4. Run the `npm install` command to install all the packages needed to run the frontend
5. Run the `ng serve --open` command to start up the frontend

The site should open automatically in your browser on url `localhost:4200`

