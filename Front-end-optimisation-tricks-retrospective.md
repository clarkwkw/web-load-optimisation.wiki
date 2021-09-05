# Background
During my development on [a local online education platform](https://www.hok6.com), I have tried out various tricks to speed up loading of front end. There is 1 question that sticks in my mind: is any of the tricks more effective than the others? 

As the platform is already live, it is not possible to undo the changes one by one and compare. Hence setting up this dummy repo to experiment.


# Set Up
- A React project with a few dummy screens
- A Heroku account with a personal pipeline linked to the Github repository
- An AWS account

# Tricks

## 1. Serve production build instead of development build
This was a braindead mistake. For a NodeJS app deployed on Heroku, if a start up script is not specified, the start command in `package.json` is used as startup command ([Heroku Docs](https://devcenter.heroku.com/articles/deploying-nodejs#specifying-a-start-script)). For a project created by create-react-app the start command is `react-scripts start`, which launches the development server.

### What's wrong with the development server?
- the bundle is not minimised
- the scripts are not named with hash (bad for caching)

## How to fix?
Explicitly specify start up command as `serve -s build` ([MR](https://github.com/clarkwkw/web-load-optimisation/pull/12/files)).

## Performance
