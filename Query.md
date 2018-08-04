# Managing Queries

There are many other ways to retrieve data with Apigo Query. You can retrieve many data at once, put conditions on the data you wish to retrieve.

## Basic Query

In many cases, there is a condition that need to specify which datas you want to retrieve. The `MFQuery` offers different ways to retrieve a list of datas. The general pattern is to create a `MFQuery`, put conditions on it, and then retrieve a List of matching `MFObject`s using the `findObjectsInBackground` method with a `MFQueryArrayResultBlock`. 

For example, to retrieve `Beacon`s data with a `name`, use the `whereKey:equalTo:` method to constrain the value for a key:

```swift
let query = MFQuery(className: "Beacon")
query.whereKey("name", equalTo: "Beacon One")
query.findObjectsInBackground { (beacons, error) in
    if let e = error as NSError? {
        // exception happen, handle the message
        return
    }
    
    // found the beacons, show in table
}
```

## Query Constraint

There are several ways to put constraints on the datas found by a `MFQuery`. You can filter out datas with a particular key-value pair with `whereKey:notEqualTo:`:

```swift
query.whereKey("name", notEqualTo: "Beacon One")
```

You can give multiple constraints, and datas will only be in the results if they match all of the constraints. In other words, it’s like an AND of constraints.

```swift
query.whereKey("name", notEqualTo: "Beacon One");
query.whereKey("major", greaterThan: 1)
```

You can limit the number of results with `limit`. By default, results are limited to 100, but anything from 1 to 1000 is a valid limit:

```swift
query.limit = 20 // limit to at most 20 results
```

You can skip the first results with `skip`. This can be useful for pagination:

```swift
query.skip = 10 // skip the first 10 results
```

For sortable types like numbers and strings, you can control the order in which results are returned:

```swift
// Sorts the results in ascending order by the beacon's major
query.orderByAscending("major");

// Sorts the results in descending order by the beacon's minor
query.order(byAscending: "minor")
```

You can add more sort keys to the query as follows:

```swift
// Sorts the results in ascending order by the beacon's major field if the previous sort keys are equal.
query.addAscendingOrder("major")

// Sorts the results in descending order by the beacon's minor field if the previous sort keys are equal.
query.addDescendingOrder("minor")
```

For sortable types, you can also use comparisons in queries:

```swift
// Restricts to major < 123
query.whereKey("major", lessThan: 123)

// Restricts to major <= 123
query.whereKey("major", lessThanOrEqualTo: 123)

// Restricts to major > 123
query.whereKey("major", greaterThan: 123)

// Restricts to major >= 123
query.whereKey("major", greaterThanOrEqualTo: 123)
```

## Query on String

Use `whereKey:hasPrefix:` to restrict to string values that start with a particular string. Similar to a MySQL LIKE operator, this is indexed so it is efficient for large datasets:

```swift
// Finds beacon's name that start with 'Beacon'.
let query = MFQuery(className: "Beacon")
query.whereKey("name", hasPrefix: "Beacon")
```

The above example will match any `MFObject` where the value in the name String key starts with “Beacon”. For example, both “Beacon One” and “Beacon Two” will match, but “First Beacon” or “Second Beacon” will not.

Use `whereEndsWith` to restrict to string values that end with a particular string.

```swift
// Finds beacon's name that end with 'One'.
let query = MFQuery(className: "Beacon")
query.whereKey("name", hasSuffix: "One")
```

The above example will match any `MFObject` where the value in the `name` String key ends with “One”. For example, “Beacon One” will match, but “One Beacon” will not.

## Counting Objects

If you just need to `count` how many datas match a query, but you do not need to retrieve all the datas that match, you can use count instead of `find`. For example, to count how many beacons have `major` greater than `123`:

```swift
let query = MFQuery(className: "Beacon")
query.whereKey("major", greaterThan: 123)
query.countObjectsInBackground { (count, error) in
    if let e = error as NSError? {
        // exception happen, handle the message
        return
    }
    
    // counting succeeded, show beacons count
}
```