# Managing Objects

Storing data on Apigo is built around the `MFObject`. Each `MFObject` contains key-value pairs of JSON-compatible data. This data is using schema, which means that you need to specify ahead of time what keys exist on each `MFObject` from our Apigo Cloud. Then you can simply set a key-value pairs you want to save, and our backend will store it.

For example, let's say you set a Beacon parameters. A single `MFObject` could contain :

```json
{
    "isActive":true, 
    "major":1, 
    "name":"Beacon One", 
    "minor":284, 
    "proximityUUID":"CB10023F-A318-3394-4199-A8730C7C1AEC"
}
```

Keys must be alphanumeric strings. Values can be `NSString`, `NSNumber`, `NSDate`, `NSNumber`, or even `NSArray` and `NSDictionary` - anything that can be JSON-encoded.

## Saving Objects

Let’s say you want to save the Beacon described above to the Apigo Cloud. The interface is similar to a `NSDictionary`, plus the `saveInBackground` method:

```swift
let data = MFObject(className: "Beacon")
// set data
data["name"] = "Beacon One"
data["proximityUUID"] = "CB10023F-A318-3394-4199-A8730C7C1AEC"
data["major"] = 1
data["minor"] = 284
data["isActive"] = true
data["timestamp"] = Date()
// execute save data
data.saveInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // data saved, show success message
}

```

## Retrieve an Object

If you need to fetch a data with the latest data that is in the cloud, you can call the `fetchInBackground` method like so:

```swift
// create data from existing objecId
let data = MFObject(withoutDataWithClassName: "Beacon", objectId: "objectId")
// fetching the data
data.fetchInBackground { (object, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // fetch data succeeded
}
```

To get the values out of the `MFObject`, there’s a getX method for each data type:

```swift
Bool isActive = data.object(forKey: "isActive") as Bool
Int major = data.object(forKey: "major") as Int
String name = data.object(forKey: "name") as String
Int minor = data.object(forKey: "minor") as Int
String proximityUUID = data.object(forKey: "proximityUUID") as String
```

If you don’t know what type of data you’re getting out, you can call `object(forKey:)`, but then you probably have to cast it right away anyways. 

The three special values have their own accessors:
```swift
String objectId = data.objectId
Date updatedAt = data.updatedAt
Date createdAt = data.createdAt
```

## Updating Objects

After getting the data, you can update your data that stored in cloud using method `saveInBackground`.

```swift
var data: MFObject // fetched data
// set data
data["name"] = "Beacon Two"
data["proximityUUID"] = "CB10023F-A318-3394-4199-A8730C7C1AEC"
data["major"] = 2
data["minor"] = 284
data["isActive"] = false
data["timestamp"] = Date()
// execute save data
data.saveInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // data updated, show success message
}
```

## Deleting Object

To delete a data from the Apigo Cloud, use method `deleteInBackground`:

```swift
var data: MFObject
data.deleteInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // data deleted successfully
}
```

## Data Types

So far we’ve used values with type `NSString` and `NSNumber`. Apigo also supports `float`, `NSDate`, and `NSNull`.

You can nest `NSDictionary` and `NSArray` objects to store more structured data within a single `MFObject`. Overall, the following types are allowed for each field in your object:

- String => `NSString`
- Number => primitive numeric values such as `Int`, `Double`, or `Float`
- Bool => `NSNumber`
- Array => `NSArray`
- Object => `NSDictionary`
- Date => `NSDate`
- Null => `NSNull`

Some examples:

```swift
Int myNumber = 42
String myString = "the number is \(myNumber)"
let myDate = Date()

let myArray = [AnyObject]()
myArray.append(myString)
myArray.append(myNumber)

let myObject = [String:AnyObject]();
myObject["number"] = myNumber
myObject["string"] = myString

let bigObject = MFObject(className: "BigObject")
bigObject["myNumber"] = myNumber
bigObject["myString"] = myString
bigObject["myDate"] = myDate
bigObject["myArray"] = myArray
bigObject["myObject"] = myObject
bigObject["myNull"] = NSNull.null
bigObject.saveInBackground()
```