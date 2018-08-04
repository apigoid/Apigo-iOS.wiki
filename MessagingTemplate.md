# Messaging Templates
Template is string content message that can possible to custom value by variable with prefix `#`. eg. Hi `#name`, please use this code `#code` to redeem point.

## Properties

* `title` -> `String`, used to store of title template.
* `content` -> `String`, used to store template content.
* `approved` -> `Boolean`, approved status of this template (readonly).


## Creating Template
```swift
let template = APMessageTemplate()
template.content = "Dapatkan diskon belanaja s.d 50% dengan menukarkan kode #kode ini."
template.title = "Promo Akhir Tahun"
template.saveInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // template saved, show success message
}
```

## Updating Templates
```swift
// saved template
var template: APMessageTemplate
template.content = "Dapatkan diskon belanaja s.d 70% dengan menukarkan kode kupon berikut #kode."
template.title = "Promo Awal Tahun"
template.saveInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // template updated, show success message
}
```

## Deleting Templates
```swift
var template: APMessageTemplate
template.deleteInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // template deleted, show success message
}
```

## Querying Templates
```swift
let query = APMessageTemplate.query()
query.findObjectsInBackground { (templates, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // templates found, show in a table
}
```