# More Than a Part-Time Job
`Manager` is a complex class with a simple goal: given a collection objects, determine if the objects are **new, old,** or **no longer exist** when compared to the previous collection. This collection typically comes from the backend, like a database, and can contain any assortment of data. `Manager` takes this data collection and compares it with its previous collection to determine if objects have been **added, removed,** or **updated**. 

The ability to manage individual objects is extremely useful when making the decision to update a view with new data. This is an alternative to destroying the view and internal data before each update. This benefits a user viewing the changing data objects - interactive elements won't show elasticity, and potentially slow table re-draws are avoided.

### Example
Create an instance of `Manager`
```js
var userManager = new Manager({
   // the name of the property that identifies each object
   // without this, Manager cannot function
   identifier : 'name'
});
```
Given some server data, tell the `Manager` to `manage` this data with the aptly named method, `manage`.

```js
var serverData_1 = {
   0 : {
      name : "Sombra",
      id : 102
      status : 0
    },
    1 : {
       name : "Widowmaker",
       id : 98,
       status : 1
    }
};

manager.manage(serverData_1);
```
The `Manager` instance now has `serverData_1` objects stored internally (as references). This can be probed via `manager.objects`. 

Given a new set of incoming server data:
```js
var serverData_2 = {
   0 : {
      name : "Sombra",
      id : 102
      status : 1
    },
    1 : {
       name : "Reaper",
       id : 99,
       status : 1
    }
};
```

The new server data shows us one object has been updated (`Sombra`), one has been removed (`Widowmaker`), and one has been added (`Reaper`). As defined in the `identifier` option, this instance of `Manager` is using object's `name` property as their unique id.

```js
manager.manage(serverData_2);
```

So what's the big deal? Why not just replace `Manager`s internal object references with the new data? Why go through all the effort of looking at each object and comparing it to the previous data passed to the `manage` method? When creating a dynamic application, where retrieved data is considered the master record, it is often the case to redraw the entire view. `Manager` makes it possible to instead update the view by maintaining the state of alive objects, destroying the views of dead objects, and simply appending new objects.

## Public Functions
`Manager` can also have individual objects added to, updated, or deleted from its own storage.

* `addObjects` - adds a collection of objects to `Manager`'s storage
* `addObject` - adds an object to `Manager`'s storage
* `getObject` - retrieves an object from `Manager`s storage, via a string id or the object reference itself
* `updateObject` - updates an object by replacing it with any identical object, or adds the object if it did not exist
* `deleteObject` - deletes an object via string id or the object reference itself
* `deleteObjects` - deletes all objects