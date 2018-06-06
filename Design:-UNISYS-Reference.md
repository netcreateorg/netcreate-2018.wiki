UNISYS is the name of our modular application communications library. 

## BACKGROUND

At the time we started creating modular Javascript web apps for STEP in 2014, there were few obvious patterns that fit our style of programming. The most popular application frameworks were EmberJS and Angular which did not include the notion of modular code resources as we were used to from more mature environments like C# and .NET. Our first pass at a system relied instead on a less popular framework named Durandal, which relied on used RequireJS to specify dependent code libraries that would be loaded before the body of the module was executed. In our first version of STEP, we used Durandal merely to load an HTML application shell with a DOM element that was accessed by a simulation engine using the ThreeJS library. To further modularize our code, we wrote a system called MASTER that handled the loading of submodules and components, initialized them in a predictable order of "phases", and then entered a timestep-driven "update phase" loop. The simulation engine (called SYSLOOP) did not care about web applications, but when STEP added remote devices (e.g. iPads) we had to add this support. To make it possible to coordinate communications simply between all devices and not go crazy, UNISYS was written to handle the difficult aspects of transactional asynchronous network messaging. 

For NetCreate, we are merging the SYSLOOP and UNISYS concepts with global state management and a single style of event/message passing. The capabilities of the new UNISYS is described below.

## CONCEPTS

UNISYS is comprised of three parts: a main system library located in `system/unisys.js` and two helper objects. 
```js
const UNISYS = require(`system/unisys`);
var   UMOD   = UNISYS.NewModule(module.id);
const UDATA  = UNISYS.NewDataLink(UMOD);
```
The following examples assume that the above has been defined.

### LIFECYCLE PHASE CONTROL

UNISYS defines several "lifecycle phases" to help coordinate how multiple modules synchronize their internal state during initialization, configuration, setting changes, and so forth.

The core functionality of lifecycle is accessed through the `UMOD.Hook()` method, which accepts a 'phasename' and an arrow function. The `Hook()` method is available on the UMOD object. Here is a simple example.
```js
UMOD.Hook('INITIALIZE',()=>{
    // your initialization code here
});
```

#### PHASES
The actual lifecycle phase names are defined in `system/event/lifecycle.js` and are currently:
```
'INITIALIZE'   - module may init empty data structures (called once)
'LOADASSETS'   - module may load assets (called once)
'RESET'        - module may clear/re-init data structures
'CONFIGURE'    - module readies itself for public use
'START'        - module may call any other module to help init itself
'UPDATE'       - module receives an update tick
'PREPAUSE'     - module should prepare to pause operation
'PAUSE'        - module is paused
'POSTPAUSE'    - module should prepare to resume operation
'STOP'         - module should handle shutdown gracefully
'UNLOADASSETS' - module can release any loaded assets
'SHUTDOWN'     - application has stopped
```


#### TRIGGERING PHASES
An application's master controller (e.g. a root level REACT component) can trigger phases by using UNISYS (not UMOD) calls. 

```js
UNISYS.EnterApp()    - 'INITIALIZE' - 'LOADASSETS'
UNISYS.SetupRun()    - 'RESET' - 'CONFIGURE' - 'START'
UNISYS.Run()         - 'UPDATE'
UNISYS.BeforePause() - 'PREPAUSE'
UNISYS.Paused()      - 'PAUSE'
UNISYS.PostPause()   - 'POSTPAUSE'
UNISYS.CleanupRun()  - 'STOP'
UNISYS.ExitApp()     - 'UNLOADASSETS' - 'SHUTDOWN'
```

Because `brunch.io` doesn't support dynamic module loading, we require also establishing a "Lifecycle Scope" based on the top-level module id (this is a path like `views/autocompletedemo/AutoCompleteDemo.jsx`). This must be set before calling any of the phase triggering calls.

```js
// view/dev-unisys/DevUnisys.jsx is the root component
// and componentDidMount() is officially when the application
// is ready to start running

componentDidMount() {
    // start the application phase
    let className = REFLECT.ExtractClassName(this);
    console.log(`${className} componentDidMount`);
    // kickoff initialization stage by stage
    UNISYS.SetScope(module.id);
    // special anonymous async/await function wrapper
    (async () => {
        await UNISYS.EnterApp(); // INITIALIZE, LOADASSETS
        await UNISYS.SetupRun(); // RESET, CONFIGURE, START
    })();
}
```
Note that the UNISYS functions are wrapped in an asynchronous "immediately-executing anonymous function", which is a peculiar requirement for the ES7 async/await feature. This is an advanced topic related to javascript "Promises", which were introduced in ES6.

#### IMPLEMENTING PHASES

For all other code that just wants to run code during a particular phase, use the `UNISYS.Hook('phasename')` function. 
```js
// immediate return example (does not block code)
UNISYS.Hook('INITIALIZE', function() {
    console.log('returns immediately');
});
```
In the example above, you just define an anonymous function that will be executed when the `INITIALIZE` phase runs. This handles most cases.

When your code has to WAIT for another operation to finish (say, during a `LOADASSETS` phase when fetching a file over the internet), you can return a Promise object that wraps your asynchronous code in a function. In the example below, the function receives the `resolve()` function that it uses to signal that its operation has completed (in this case, waiting 1000 milliseconds with a `setTimeout()` call)
```js
// blocking example (uses Promise)
UNISYS.Hook('INITIALIZE', function () {
    let p = new Promise(function (resolve,reject) {
    setTimeout(
        () => {
            resolve(1);
            console.log('returns after 1000ms');
        },
        1000
    ); // setTimeout
    }); // new Promise
    return p;
}); // Hook('INITIALIZE'...)
```
While it looks complicated, it allows any module implementing a LIFECYCLE phase to "easily" introduce asynchronous operations that prevent further phases from running without writing special-case code. 

NOTE: Promises and async/await are confusing topics. You can think of a Promise as a kind of branching queue, with 'resolve' (success) and 'reject' (failure) conditions that are used to advance or stop the queue. The queue is created by creating at least one Promise-wrapped function. If the Promise-wrapped function returns ANOTHER Promise, it adds on to the queue of Promises. If the Promise-wrapped function returns a value (including void), this is the same as `resolve(value)` and the promise is fulfilled (it's a magic assumption). Not all promises need to return a value either, if you are just using it for asynchronous control. 

NOTE: If your function wants to access other variables outside the function declaration, you may need to be aware of closure rules (or use just use an arrow function) to ensure that this data is still accessible when the function is executed; if you notice that you are getting undefined values when your code runs (particularly when using `this`) that is probably what is going on.

### STATE DICTIONARY

UNISYS maintains a **state dictionary** that stores shallow objects containing properties, keyed by a 'namespace'. 

A programmer can organize groups of related properties by namespace, using a setter function to update the object and a subscriber function to request updates about a namespace's state changes. `UDATA.SetState()` is modeled closely after REACT's use of `setState()`.

``` js
// set state in 'namespace' by adding new values
UDATA.SetState( 'namespace', { prop:'value'} [,src_uid] );
// retrieve the full state object in 'namespace'
let state = UDATA.State('namespace');

// subscribe/unsubscribe to changes to 'namespace'
let stateHandler = (stateChangeObj)=>{ /*code*/ };
UDATA.OnStateChange( 'namespace', stateHandler [,dst_uid] );
UDATA.OffStateChange( 'namespace', stateHandler );
```

### UNISYS MODULES AND EVENTS

If you want to send/receive messages using the UNISYS event system, use the UNISYS DATALINK (UDATA):
```js
var   UMOD   = UNISYS.NewModule(module.id);
const UDATA  = UNISYS.NewDataLink(UMOD);

// example handler for receiving messages
function ExampleHandler (data) { 
    console.log('received data',data);
    data.fish = data.fish || 'added a fish';
    return data;
}

// enable message receving for 'MY_MESSAGE'
UDATA.Register('MY_MESSAGE',ExampleHandler);
// disable message receiving
UDATA.Unregister('MY_MESSAGE',ExampleHandler);
// send a message
UDATA.Call('MY_MESSAGE', { hi: 'hello' });
// send a message and receive a response
UNODE.Call('MY_MESSAGE', { hi: 'hello' }, function (data) {
    console.log('received data back',data);
})
```
NOTE: The `Register/Unregister/Call` methods are almost exactly the same as the methods for general events `On/Off/Emit`, and in fact share the same event string dictionary and the same code in `system/objects/emitter`. Don't name an event the same as a message string!

## UPCOMING EXTENSIONS

### NETWORKING

One of the difficulties in writing a networked web application is the amount of data communications and synchronization that has to happen between multiple devices running the webapp. The previous version of UNISYS implemented a message system that was highly reliable and predictable. We are going to extend it so the EVENT SYSTEM described above can be extended to the network (replacing the old methods) and STATE can be easily shared across all devices. The advantage of this is that the same REACT and STATE changes will automatically trigger updates whether they happen locally or through a network state update. This will make it possible to iterate on interesting system ideas without having to do a lot of yucky asynchronous network coding or making database calls. It can all be done in pure Javascript + UNISYS.

### APP MODES AND TRANSACTION LOGIC

The STATE system is useful for data-driven REACT webapps that also can work with our modular Javascript system, which gives us a lot of flexibility. Extending the STATE system with additional types of object will help us manage **conditional rendering** as an application mode, and support **sequences of UI changes related to task workflow** as well. This requires coming up with a good modeling language for representing how the app conditionally renders data and determines what controls to enable/disable as the substeps of a transaction are handled. I have some ideas on how to do this, and it hopefully will allow us to make systematic user experience improvements for data entry.