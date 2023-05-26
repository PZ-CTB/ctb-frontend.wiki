# Startup Guide

To get started with the project, follow the instructions below:

## Downloading the Project

To download the project, you can either go to the official GitHub repository at [https://github.com/PZ-CTB/ctb-frontend](https://github.com/PZ-CTB/ctb-frontend) and click on the "Download" button, or you can execute the following command in your terminal:

git clone https://github.com/PZ-CTB/ctb-frontend.git

Installing NPM
NPM (Node Package Manager) is required to install and manage the project's dependencies. To install NPM, follow the instructions for your specific operating system:

Windows: Visit the official Node.js website at https://nodejs.org/ and download the installer. Run the installer and follow the prompts to install Node.js, which includes NPM.
MacOS: There are multiple ways to install Node.js and NPM on MacOS. One popular option is to use Homebrew. Open a terminal and run the following commands:
bash
Copy code
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install node
Linux: The method to install Node.js and NPM may vary depending on your Linux distribution. One common approach is to use the package manager for your distribution. For example, on Ubuntu, you can use the following commands:
bash
Copy code
sudo apt update
sudo apt install nodejs npm


## Running the Application

To run the application locally, make sure you have Node.js and npm installed. Then, navigate to the project directory in your terminal and execute the following commands:

`npm install`

`npm start`


The `npm install` command will install all the necessary dependencies for the project.

The `npm start` command will run the application in development mode. To view the application, go to [http://localhost:3000](http://localhost:3000) in your browser. The page will automatically reload whenever you make any changes to the source code.

## Building the Application

`npm run build`: Builds the application in production mode and outputs the build files to the "build" directory. It correctly bundles React in production mode and optimizes the build for the best performance.

Feel free to explore and modify the source code to suit your needs!
