Add the namespace reference

``` C#
using CI.TaskParallel;
```

## Initialise the plugin

Initialises the dispatcher which is used to integrate with the UI thread - you only need to call this once when your application starts

``` C#
UnityTask.InitialiseDispatcher();
```

## Thread safety

Unity gameobjects cannot be updated from background threads, if you need to modify one then it should be done using one of the RunOnUIThread methods.