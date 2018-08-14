```
WORK IN PROGRESS - LAST UPDATED 12/19/2018
Current dev system is MacOS 10.12.x (Sierra)
```

#### 1. Install the Development Environment

Prerequisites: **Git** and **Node**. 

Git will be available if you've installed [XCode Command Line Tools](https://developer.apple.com/xcode/). You might be able to install the command line tools by going to the terminal and typing `xcode-select --install`, but I'm not sure if xcode already has to be installed.

For Node, I'm **recommending using Node Version Manager (NVM)**, which can be installed after you've installed XCode Command Line Tools *and* have accepted the agreement. Here are [instructions for installing NVM on Mac](Installation-Notes-(Supplemental)#nvm-on-mac).

```
nvm install 9.5
nvm use 9.5
```

This project uses **[`brunch`](http://brunch.io/)** for managing the Javascript code compiling and application server. Once you have installed `nvm` and are using the right version of Node. You'll need to install the global version once as follows:
```
npm install -g brunch
```

That's it! You can optionally install [suggested tools](Installation-Notes-(Supplemental)#dev-tools).

#### 2. Grabbing the Source Code

Next, find a place on your hard drive to store the project. I used `~/dev` for storing all my javascript projects. Then clone the repo from Github:
```
cd ~/dev
git clone https://github.com/daveseah/netcreate-2018.git 
```
The above creates a folder in `dev` called `netcreate-2018`. Next jump into the folder and execute the following commands in terminal:
```
cd netcreate-2018/build
npm install
```
This should load all the dependencies from the Internet. After the updates have completed, you should be able to run the project by going the `build` directory and typing the following command:
```
npm run dev
```
This will compile the project and start the application server. Open a browser and go to `localhost:3000` and you should see the app run.

#### 3. Updating the Code

Periodically you might update your repo by doing a git pull through SourceTree. Make sure you run `npm install` afterwards, as it's quite likely that there are new dependencies in the libraries if it's been a while since your last pull.
