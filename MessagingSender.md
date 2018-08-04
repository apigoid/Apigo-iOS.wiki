# Messaging Senders
Sender is number that plot by admin for sending message, you can't subscribe number that not in backend list. The number that allowed to subscribe are  : FREENUM0, FREENUM1.

## Properties 

* `number` -> `String`, used to store number object id.
* `price` -> `Number`, used to store price of this number (readonly).
* `active` -> `Boolean`, used to store status active this record (readonly).


## Creating Sender
```swift
let sender = APMessageSender()
sender.number = "FREENUM1"
sender.saveInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // sender saved, show success message
}
```

## Updating Sender
```swift
// saved sender
var sender: APMessageSender
// changing new number
sender.number = "FREENUM0"
sender.saveInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // sender updated, show success message
}
```

## Deleting Sender
```swift
// saved sender
var sender: APMessageSender
sender.deleteInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // sender deleted, show success message
}
```

## Querying Sender
```swift
let query = APMessageSender.query()
query.findObjectsInBackground { (senders, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // senders found, show in a table
}
```