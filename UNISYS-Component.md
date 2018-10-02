[pr23]:https://github.com/daveseah/netcreate-2018/pull/23

## WHAT IS UNISYS COMPONENT

In [#23][pr23] we introduced `UNISYS.Component`, which is an extension of `REACT.Component`. It communication between React components and other modules in our system with much less boilerplate.

## UNISYS LIFECYCLE

To effectively communicate with other UNISYS modules, you need to be aware of **what** you can do, and the **expected order** you can do them. In UNISYS, we call this the **lifecycle** of the application. 

UNISYS is the controller of the webapp lifecycle, responsible from initial load of raw javascript to final rendering. The lifecycle is divided into **phases** that *MUST COMPLETE IN ENTIRETY* before the next phase is executed. 

* For a definitive definition of our lifecycles, see `client-lifecycle.js`.
* To see the implementation of the lifecycle, see `init.jsx`.

## REACT and UNISYS LIFECYCLE

Our apps use REACT for the AppShell, which is not user-changeable. Our apps are called "Views" and are rendered inside the AppShell.

*( The root REACT view is defined in `init-appshell.jsx` is managed by UNISYS such that `ReactDOM.render()` executes *after* `INITIALIZE`, `LOADASSETS`, and `CONFIGURE` phases have completed.

* Views (e.g. `NetCreate.jsx`) render inside of the AppShell, and is what we think of when we say "app" within our system.

* The view's constructor is where you can **register state and message handlers** for the component. However, you SHOULD NOT USE any UNISYS message or state services that are defined in OTHER React components, because they may not yet exist. Use the constructor for constructing only. All stand-alone UNISYS service modules "should" be accessible at the end of CONFIGURE, so they can be used in your constructor.

* UNISYS renders the View (e.g. `NetCreate.jsx`) through a `ReactDOM.render()` call to draw the system. After that, `the DOM_READY`, `RESET`, `START` and `APP_READY` phases execute in UNISYS modules. 

Your React components have access to these phases through new methods `OnDOMReady(callback)`, `OnReset(callback)`, `OnStart(callback)`, `OnAppReady(callback)` and `OnRun(callback).` You can use these hook replacements to know when to access other React component UNISYS state or message services, since they will have all been initialized by the time OnStart() fires.

Put your component into the default state by subscribing to `OnReset()`, and get it ready to run when `OnStart()` is fired. `OnAppReady()` will fire when UNISYS needs the app to register any information to the network before it will receive net messages, and finally `OnRun()` will fire when it's time to RUN.

