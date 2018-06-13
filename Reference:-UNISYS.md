## WHAT IS UNISYS

UNISYS is the name of our modular application data+communications library. It implements message-based lifecycle, event, and state management for web apps. It was designed to make communication between different module types (i.e. REACT and D3) and hierarchically nested components (REACT child components) as direct as possible while still imposing a logical structure that can be extended across a network.

### WHY UNISYS?

At the time we started creating modular Javascript web apps for STEP in 2014, there were few obvious patterns that fit our style of programming. The most popular application frameworks were EmberJS and Angular which did not include the notion of modular code resources as we were used to from more mature environments like C# and .NET. Our first pass at a system relied instead on a less popular framework named Durandal, which relied on used RequireJS to specify dependent code libraries that would be loaded before the body of the module was executed. In our first version of STEP, we used Durandal merely to load an HTML application shell with a DOM element that was accessed by a simulation engine using the ThreeJS library. To further modularize our code, we wrote a system called MASTER that handled the loading of submodules and components, initialized them in a predictable order of "phases", and then entered a timestep-driven "update phase" loop. The simulation engine (called SYSLOOP) did not care about web applications, but when STEP added remote devices (e.g. iPads) we had to add this support. To make it possible to coordinate communications simply between all devices and not go crazy, UNISYS was written to handle the difficult aspects of transactional asynchronous network messaging. 

For NetCreate, we are merging the SYSLOOP and UNISYS concepts with global state management and a single style of event/message passing. The capabilities of the new UNISYS is described below.

## UNISYS CONCEPTS

UNISYS is comprised of three parts: a main system library located in `system/unisys.js` and two helper objects. 
``` js
const UNISYS = require(`system/unisys`);
var   UMOD   = UNISYS.NewModule(module.id);
const UDATA  = UNISYS.NewDataLink(UMOD);
```
Through these modules, UNISYS provides the following support:

* **[LIFECYCLE: Phase-based Code Execution](#lifecycle-phase-control)** - Code modules can register to system events such as INITIALIZE and LOADASSETS to run code at particular times during the application lifecycle. Code can be assured that EVERY module will have completely finished executing the previous phase, so dependencies are reliable. 
* **[GLOBAL STATE: Namespace-addressible State Change Notification](#global-sate)** - Code modules can access a shared state object and subscribe to changes in sets of properties. REACT components can use this subscription mechanism, along with its own `setState()` method, to access a shared application state without the contortions of forwarding props or using ReactRedux. Other components outside the REACT component ecosystem can access the same state and subscription mechanism, enabling cross-module communication.
* **[GLOBAL EVENTS: Message-based event passing](#global-events)** - Code modules can define their own events easily, for invocation by other UNISYS subscribers, using a simple syntax.
* **[GLOBAL REMOTE PROCEDURES: Message-based asynchronous callback chains](#global-remote-procedure-calls)** - Code modules can register message handlers that receive a `data` object, optionally returning a response to the original caller asynchronously with support for chains of transactions. This also works across the network, simplify inter-application network communication.

---

## LIFECYCLE PHASE CONTROL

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
UNISYS.SystemInitialize() - 'INITIALIZE'
UNISYS.EnterApp()         - 'LOADASSETS'
UNISYS.SetupRun()         - 'RESET' - 'CONFIGURE' - 'START'
UNISYS.Run()              - 'UPDATE'
UNISYS.BeforePause()      - 'PREPAUSE'
UNISYS.Paused()           - 'PAUSE'
UNISYS.PostPause()        - 'POSTPAUSE'
UNISYS.CleanupRun()       - 'STOP'
UNISYS.ExitApp()          - 'UNLOADASSETS' - 'SHUTDOWN'
```

Because `brunch.io` doesn't support dynamic module loading, we require also establishing a "Lifecycle Scope" based on the top-level module id (this is a path like `views/autocompletedemo/AutoCompleteDemo.jsx`). This must be set before calling any of the phase triggering calls.

```js
// view/dev-unisys/DevUnisys.jsx is the root component
// and componentDidMount() is officially when the application
// is ready to start running

// this is outside of the React root
// it sets the scope to module.id, and also 
// executes the INITIALIZE phase
UNISYS.SystemInitialize( module.id );

class MyComponent extends React.Component {
    [...]    
    componentDidMount() {
        // UNISYS anonymous async/await function wrapper
        (async () => {
            await UNISYS.EnterApp(); // INITIALIZE, LOADASSETS
            await UNISYS.SetupRun(); // RESET, CONFIGURE, START
        })();
    }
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

## GLOBAL STATE

UNISYS maintains a **state dictionary** that stores shallow objects containing properties, keyed by a 'namespace'. 

A programmer can organize groups of related properties by namespace, using a setter function to update the object and a subscriber function to request updates about a namespace's state changes. `UDATA.SetState()` is modeled closely after REACT's use of `setState()`.

``` js
// set state in 'namespace' by adding new values
UDATA.SetState( 'namespace', { prop:'value'} );
// retrieve the full state object in 'namespace'
let state = UDATA.State('namespace');

// subscribe/unsubscribe to changes to 'namespace'
let stateHandler = (stateChangeObj)=>{ /*code*/ };
UDATA.OnStateChange( 'namespace', stateHandler );
UDATA.OffStateChange( 'namespace', stateHandler );
```

## GLOBAL EVENTS

To register your own application events, use the UDATA datalink object.
``` js
var   UMOD  = UNISYS.NewModule( module.id );
const UDATA = UNISYS.NewDataLink( UMOD );

// event handler function
let MyHandler = (eventName, data)=>{
    switch (eventName) {
        case 'myeventname':
            console.log('received my event!');
            break;
        default : 
            throw Error(`unhandled event <${eventName}>`);
    }
};

// create event handler
// note: multiple event handlers can be registered in any code module
// for the same event
UDATA.On('myeventname', MyHandler);
// emit the event ()
UDATA.Emit('myeventname', { hello:'this is my data'});
UDATA.Broadcast('myeventname', { hello:'this is also my data'});
// disable the handler
UDATA.Off('myeventname', MyHandler);
```

`Emit()` will ensure that the message does not also get sent BACK to the originating UDATA source. This is useful for code modules that both send and receive the same event with peers. 

`Broadcast()` will send the message to all implementors, even the originating code module. This is useful for using events to separating the setting and saving of state, or for general status events.

## GLOBAL REMOTE PROCEDURE CALLS

A variation of the Global Events system is to define remote procedure calls that can als **return values asynchronously.** This works not only within the application, but across the network as well without specifying a network address. "The message is the address" is how you can think about it.

The semantics are similar to Global Events, but use a different set of calls and parameters.
```js
var   UMOD   = UNISYS.NewModule( module.id );
const UDATA  = UNISYS.NewDataLink( UMOD );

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

## WORK IN PROGRESS

#### NETWORKING

Currently networked remote procedure calls is not implemented, but is next in line. This requires porting of old code both to the client and server, updating it to use our streamlined semantics and data structures.

#### EXTENDED CALL CHAINS

The remote procedure call system currently accepts a single callback. Our old implementation supports "sequences", but today we would want to use **Promises** instead. This will simplify some complicated inter-application synchronization issues (e.g. saving a file to the server, and then refreshing the display when the file has been reported saved).


#### APP MODES AND TRANSACTION LOGIC

Handling **conditional rendering** of UI features is an extension of a well-ordered application state manager, so providing utility methods for detecting/setting/switching these conditions AND receiving notification will further the GUI logic by avoiding "magic flags" buried in a code module.

**Application modes** are a superset of conditional rendering, determining what sets of features are enabled/disabled under what conditions. Utility methods that help detect and manage the data structures that must be updated during mode changes, and integrating this into the regular LIFECYCLE management, may help reduce code complexity further.

For multi-step UI operations, **transaction/workflow support** would provide a way to manage the setting and data elements of "conditional rendering" and "application mode logic" in a managed way. This would hypothetically help with more complicated interactions with a combination of modal and non-modal steps to achieve a certain end. This is a form of modeling the interaction possibilities of a well-ordered object-manipulation interface that by necessity has some verb-driven elements.

