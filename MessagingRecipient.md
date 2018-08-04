# Messaging Recipients
Recipient is number that plot by user for receiving message. This module is used to send broadcast, with template, and broadcast with template.

## Properties

* `number` -> `String`, used to store number of recipient validate min.9 max.15 start with 62.
* `group` -> `String`, used to store group name.
* `params` -> `Object`, used to store params value of template validate json object string.


## Creating Recipient
```swift
let recipient = APMessageRecipient()
recipient.number = "6281234567890"
recipient.group = "IT"
recipient.params = [
    "kode": "901"
]

recipient.saveInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // recipient saved, show success message
}
```

## Updating Recipient
```swift
// saved sender
var recipient: APMessageRecipient
// changing data
recipient.number = "6281234234234"
recipient.group = "Staff"
recipient.params = [
    "kode": "902"
]

recipient.saveInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // recipient updated, show success message
}
```

## Deleting Recipient
```swift
// saved recipient
var recipient: APMessageRecipient;
recipient.deleteInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // recipient deleted, show success message
}
```

## Querying Recipient
request :
```swift
let query = APMessageRecipient.query()
query.findObjectsInBackground { (recipients, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // recipients found, show in a table
}
```