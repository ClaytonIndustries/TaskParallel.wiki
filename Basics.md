Add the namespace reference

``` C#
using CI.TaskParallel;
```

## Creating and running UnityTasks

### Create a UnityTask that doesn't return a value

``` C#
var unityTask = new UnityTask(() =>
{
    // Do some work on a background thread
});
unityTask.Start();

// This can be simplified using the static Run method
var unityTask = UnityTask.Run(() =>
{
    // Do some work on a background thread and then return a value
    return 0;
}); 
```

### Create a UnityTask that returns a value

``` C#
UnityTask<int> unityTask = new UnityTask<int>(() =>
{
    // Do some work on a background thread and then return a value
    return 0;
});
```

### The static Run method can be used to quickly create and run UnityTasks

``` C#
UnityTask.Run(() =>
{
    // Do some work on a background thread and then return a value
    return 0;
});
```

## Integrating with the UI thread

Unity gameobjects cannot be interacted with from background threads, so we must run code that interacts with them on the UI thread. A continuation can be used with takes the result of the previous UnityTask (if there was one) and then runs the following action on the UI thread

``` C#
UnityTask<int> unityTask = new UnityTask<int>(() =>
{
    // Do some work on a background thread and then return a value
    return 0;
}).ContinueOnUIThread((r) =>
{
    // Update a gameobject with the result of the previous UnityTask
    ResultText.text = "The result is: " + r.Result.ToString();
});
```

The static RunOnUIThread method can also be used

``` C#
UnityTask.RunOnUIThread(() =>
{
    // Update a gameobject
});
```