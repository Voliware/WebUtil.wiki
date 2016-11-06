# More Than a Part-Time Job
`Manager` is a complex class with a simple goal: given an object-of-objects, determine if the objects are **new, old,** or **no longer exist**. This object-of-objects typically comes from the backend, like a database, and can contain any assortment of data. `Manager` takes this data collection and compares it with its previous collection to determine if objects have been **added, removed,** or **updated**. 

The ability to manage individual objects is extremely useful when making the decision to update a view with new data, update old data, or remove objects that no longer exists. This is an alternative to clearing the view and internal data. Using this method, one can update a view without first destroying it. This benefits a user viewing the changing data objects - interactive elements won't show elasticity, and potentially slow table re-draws will not occur.

