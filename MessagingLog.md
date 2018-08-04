# Messaging Logs

History data of sending message (SMS, MMS, and USSD)is collected in this module. User can get all of this data or spesific by Message Type.

## Properties
All fields are readonly.
* `transactionId` -> `String`, unique id that recive from third party of telco.
* `sender` -> `String`, sender of message.
* `recipient` -> `String`, recipient of message.
* `content` -> `String`, content of message.
* `msgType` -> `String`,  type of message : sms, mms, or ussd.
* `sendTime` -> `Date`, time of sending message.
* `receiveTime` -> `Date`, time of receiving message.
* `sandBox` -> `Bool`,  type of call this api (sandBox:true --> only save data).
* `status` -> `String`, status of sending message : sending and sent.

## Querying Logs
```swift
let query = APMessageLog.query()
query.findObjectsInBackground { (logs, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // show logs in a list
}
```