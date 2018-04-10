## The Developer Experience (DX)

We have strived to make NetCreate's development environment easy-to-deploy and use. This not only makes it nicer to use for Inquirium, but we also hope it encourages collaboration by making operational concepts straightforward as we can. We think this will help generalist/casual programmers focus more on making something happen than having to muddle-through a lot of arbitrary boilerplate code. 

An important secondary goal for designing the development environment is to make it helpful for learning programming concepts and best practices by playing with the code through modification. The motivation here is not to teach programming to people (though maybe it could be useful in that context), but is to help us be more productive in implementing features and extending the system. The primary way we're doing this is by making sure that there is enough context within the code itself to infer what it's doing and where to find more information about it. We've tried to organize the internals of the project (e.g. directory structure, code style) in a way that promotes clarity at the expense of being a bit verbose.

## NetCreate DX Features

NOTE: not writing this for a general audience or explaining terms because that is not strictly part of the delivery, just calling out the technical whys and hows. Can explain in person during our calls if there is interest.

### Development Tools

* Using Brunch.io as our build tool. It's modern and fast, replacing three or four separate tools and simplifying our modular javascript. Specifically it handles transpiling JSX, enabling ES7 features, concatenating source libraries into single files, CommonJS-style module loading in the browser, and live code refresh-and-run features. 
* Using NPM as our package manager for both server and client side javascript, replacing Bower for client-side management as per current practice.
* NPM is also now our main script runner, following current practice. These scripts invoke other tools (like Brunch), but the interface is consistent.
* EditorConfig is used to enforce text encoding, tabbing, and line-ending standards. Requires plugin installation for some text editors, but this keeps our Git repo from flip-flopping between different-but-meaningless whitespace changes.

### Main Front-facing Libraries

* Bootstrap 4 is the most recent version of the popular CSS framework. We are using ReactStrap, a set of React components that implement Bootstrap 4-style widgets, which mirrors Bootstrap 4 conventions the React way. This makes writing components much less complicated compared to straight HTML Bootstrap, though there are some conventions (e.g. event handling) that are not immediately clear from the ReactStrap documentations. 
* React is the popular framework providing a nice way to create a web app GUI. It is relatively simple conceptually, though it is often not concisely explained. While the basic operation of React is straightforward, making it work with other code requires quite a few mental gymnastics.
* D3 is the visualization library we are using. It is a framework that is somewhat like React in that it creates widgets, but is designed for information graphics rather than user interface components. Because it shares that role with React, they "fight each other" by having different approaches to managing the display. 

### Under the Hood

The NetCreate webapp uses Bootstrap 4, React, and D3 for the visual aspects of the application. Under the hood, we have to get them all to behave with each other by writing an operating system layer. We also need to make it obvious what code runs when, and when certain resources are allowed to be updated. This is made more difficult because of the asynchronous nature of web apps in general; javascript is very much reactive and "event driven", so understanding the events and designing an event management system is another significant challenge.

* NetCreate's underlying code manages system services, the application lifecycle, and communication between components anywhere on the network in a logical manner. This module is called UNISYS by Inquirium, and we're expanding it to help us prototype more quickly by handling the messy stuff.
* NetCreate's file structure is divided into directories for system code, server code, reusable components, and web app "views". A view is any code that displays something in the browser; you can think of a view as being the user-visible part of a program that's been written for our development environment. There can be multiple views associated with a program, and the NetCreate system can support multiple programs defined in the same environment.
* NetCreate appears to the user as a web application with a NavBar. Each navigation link points to a View, which renders the associated HTML below the NavBar and loads any associated code. Every View is associated with a directory that contains that associated code and possibly image assets. 
* To create a new webapp within the system, you can duplicate an existing View folder and add a link to it the main AppShell file. The system is designed to concentrate changes to the minimum number of source files, so it should just work.

There are two kinds of Views we support: the default UNISYS view and a special "stand-alone HTML" view. The stand-alone view allows us to support arbitrary javascript code and display it within NetCreate. For example, if someone found a cool D3 demo on the Internet, they could copy it to the special "htmlviews" folder into a subdirectory, add a route to it in the AppShell file, and look at it inside our environment. This is good for several reasons:

* Because it can be any stand-alone HTML+Javascript combination, you don't need to rewrite it so it works inside another program environment. This is quite time consuming because most Javascript example code is written assuming it has complete control over the browser. This lowers friction for collaborators too.
* It uses NetCreate itself as the collaboration tool in conjunction with GitHub and its pull request model for contributing code. This makes it easier to distribute and compare the same user experience. 
* Our module system has been tweaked to grant access to UNISYS and all other system services, so you can optionally enhance the demo (with some limits) by loading our modules and using them. The primary example on our mind is using a DATASTORAGE module to provide data to the standalone demo, which is tweaked until it works. Or, contributing programmers who want to visualizing our data can write any Javascript code they want and access our DATASTORAGE module without understanding the complete system. 




