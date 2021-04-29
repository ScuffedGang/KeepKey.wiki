## Table of Contents
* [Overview](#overview)
* [User Guide](#user-guide)
* [Developer Guide](#developer-guide)
* [The Developers](#the-developers)

## Overview
![](https://github/com/ScuffedGang/KeepKey/blob/main/wiki/landing.png)
![test](https://github.com/ScuffedGang/KeepKey/blob/main/wiki/add-key.png)

KeepKey is a website for users to store passwords or secret keys. It will be able to take the username/email, password, what the credentials are for, and optionally a website for quick access. This application can also be used to store secret keys such as PINs. The only way for the user to obtain this information is if they have access to the account holding it. Each user profile will have a different database that stores their credentials. 

## User Guide
This section provides a walk-through of the KeepKey user interface and its capabilities. You may get to the direct site by clicking on the section header. 
*Note: You will need to be logged into the correct accounts for certain pages.

### [Sign in & Sign up]
To sign in, click on the "Sign in" button on the top right.
![](https://github/com/ScuffedGang/KeepKey/blob/main/wiki/sign-in.png)

If you have not created an account yet, you can click on "Sign Up" following the previous step.
![](https://github/com/ScuffedGang/KeepKey/blob/main/wiki/sign-up.png)

### [Profile]
By clicking on your name on the right of the navigation bar, you can access your profile page.
![](https://github/com/ScuffedGang/KeepKey/blob/main/wiki/profile.png)

### [My Keys]
After signing in, you can click on "My Keys" on the navigation bar to view the credentials you have saved.
![](https://github/com/ScuffedGang/KeepKey/blob/main/wiki/my-keys.png)

To view your credentials and information related to it, click on the information icon to view it.
![](https://github/com/ScuffedGang/KeepKey/blob/main/wiki/my-keys-modal.png)

### [Add Keys]
To add a key, you can click on "Add Key" in the "My Keys" page.
![](https://github/com/ScuffedGang/KeepKey/blob/main/wiki/add-key.png)

### [Edit Keys]
To edit a key, you can click on edit icon on the card of the credential you want to edit.
![](https://github/com/ScuffedGang/KeepKey/blob/main/wiki/edit-key.png)

## Developer Guide
This section provides information of interest to Meteor developers wishing to use this code base as a basis for their own development tasks.

### Installation

First, [install Meteor](https://www.meteor.com/install).

Second, visit the [KeepKey Application Repo](https://github.com/ScuffedGang/KeepKey), and fork the repo or download the ZIP file.

Third, cd into the KeepKey/app directory and install libraries with:

```
meteor npm install
```

Fourth, run the system with:

```
meteor npm run start
```

If all goes well, the application will appear at [http://localhost:3000](http://localhost:3000).

### Application Design

KeepKey is based upon [meteor-application-template-react](https://ics-software-engineering.github.io/meteor-application-template-react/) and [meteor-example-form-react](https://ics-software-engineering.github.io/meteor-example-form-react/). Please use the videos and documentation at those sites to better acquaint yourself with the basic application design and form processing in KeepKey.

## Initialization

The [config](https://github.com/ScuffedGang/KeepKey/tree/main/config) directory is intended to hold settings files.  The repository contains one file: [config/settings.development.json](https://github.com/ScuffedGang/KeepKey/blob/main/config/settings.development.json).

This file contains default definitions for Profiles.

## Quality Assurance

### ESLint
KeepKey includes a [.eslintrc](https://github.com/bowfolios/bowfolios/blob/master/app/.eslintrc) file to define the coding style adhered to in this application. You can invoke ESLint from the command line as follows:

```
meteor npm run lint
```

ESLint should run without generating any errors.

It's significantly easier to do development with ESLint integrated directly into your IDE (such as IntelliJ).

### Further Enhancements
* UI Changes and Enhancements to make it more user friendly and attractive

## The Developers
All developers are current ICS students at the University of Hawaii at Manoa and have their foundation built from courses taken here.
* Bailey Borengasser (baileykb) 
* Michael Johnson (mj66)
* Kevin Nguyen (nk279)
* Nathan Zenger (nzenger)


