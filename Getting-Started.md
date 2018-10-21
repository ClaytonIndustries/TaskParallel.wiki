## Initialise the plugin

Initialises the dispatcher which is used to integrate with the UI thread

``` C#
UnityTask.InitialiseDispatcher();
```

## Thread Safety

Unity gameobjects cannot be updated from background threads, if you need to modify one then it should be done using one of the RunOnUIThread methods.