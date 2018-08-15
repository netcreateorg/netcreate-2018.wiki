```
WORK IN PROGRESS - LAST UPDATED 08/15/2018
Current dev system is MacOS 10.13.x (High Sierra)
```

## Installing the Development Environment

If you are installing on a clean system, you will need to install **[`Git`](https://git-scm.com/)** and **[`Node`](https://nodejs.org/en/)** (as managed by **[`nvm`](https://github.com/creationix/nvm/#installation)**). 

1. open **Terminal** app
2. enter `cd ~; mkdir dev` (creates a 'dev' directory in your user folder)
3. enter `xcode-select --install` (accept dialog box, then wait for completion)
4. enter `mkdir .nvm; touch .bash_profile` (create necessary files and directory in your user folder)
5. enter `curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash` (install nvm; double-check that this is up-to-date on [official nvm install page](https://github.com/creationix/nvm#installation))
6. enter `cd dev` (switch to your 'dev' folder)
7. enter `nvm install 9.5` (install the minimum required version of nodeJS)
8. enter `nvm use 9.5` (tell system to use nodeJS 9.5, which you just installed)

This project requires **[`brunch`](http://brunch.io/)**, a command-line build tool for managing code compilation. You'll need to install the brunch tool **once**:

* enter `npm install -g brunch`

Here are the [supplemental notes](Installation-Notes-(Supplemental)) on the installation process and other useful dev tools. Or just contact Dave or Ben.

## Download and Run the Source Code

In Terminal change your working directory to where you will be keeping the NetCreate code. I use `~/dev` here as the example. 

Clone the repo from Github:

1. open **Terminal** app
2. enter `cd ~/dev`
3. enter `git clone https://github.com/daveseah/netcreate-2018.git`
4. enter `cd netcreate-2018/build`
5. enter `npm install`
```
This should load all the dependencies from the Internet, which may take several minutes.

Run the project from the `build` directory:

* enter `npm run dev` (compile and run the project)
* open Chrome and browse to **localhost:3000*

For status messages, both Terminal and the Chrome Javascript console will emit information. If you **encounter a problem**, please grab a **screenshot of the problem** that shows the problem with the Terminal and console information and contact us.

## Updating the Source Code

Periodically you might update your repo by doing a git pull through the **SourceTree** app. Make sure you run `npm install` afterwards, as it's quite likely that there are new dependencies in the libraries if it's been a while since your last pull.
