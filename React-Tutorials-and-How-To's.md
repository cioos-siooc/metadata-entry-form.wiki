## Background
React is a javascript framework that combines templating, rerendering during user activity and reusable components. We've chosen Material-UI as a CSS framework to give us a functional, responsive and modern website without having to create the web components ourselves.

You can find more about react here: https://reactjs.org/
You can find more about Material-UI here: https://material-ui.com/

## Setup
To write React code you need Node.js and your favourite IDE or text editor. I'm biased towards Visual Studio Code for javascript development (https://code.visualstudio.com/)

### Node and npm Installation

Windows: Install node from here: https://www.npmjs.com/get-npm. 

Linux: Install node with instructions from https://github.com/nodesource/distributions#installation-instructions

e.g.

`curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install -y nodejs`

Where the setup version should match the version on the first line of the Dockerfile (e.g. For version 10, this was "FROM node:10-alpine").