# Overview

## Responsibilities
The controller.js files handle the requests made to our /api/ routes.

## Strategy
The controller.js files have the most variety in what they will have to do, so the plan is to keep them flexible. Functions here are either meant to 1. handle API requests, or 2. be a helper for the first type of function. Controller functions may use the same process more than once so helper functions in util.js or the same controller file are essential.

## Organization
The controller files are separated into the areas we want them to handle.
So far we have:
* companyContoller.js - company features
* influencerContoller.js - influencer features
* jobContoller.js - job features
* notificationContoller.js - notification features
* userContoller.js - user features


## How to Add
1. Make sure to follow the organizational pattern above.
2. Follow the general internal pattern of the other functions.
3. When appropriate, add a new controller file for new features.
4. If something serious needs changing, please mention the issue in a team meeting and in the meantime add a new helper function to solve your problem.
