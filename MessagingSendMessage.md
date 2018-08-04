# Send Message
This module is handling function for sending sms, mms, or ussd with 4 types sending method :

* `Template` -> This method used to sending message with template refer to templateId in _MessageTemplate.
* `BroadCast with Template` -> this method used to sending message refer to _MessageRecipient and _MessageTemplate.  

## Send Template
### Properties 

* `sender` -> `String`, sender number, refer to data in `APMessageSender`.
* `recipient` -> `String`, recipient number.
* `templateId` -> `String`, objectId, refer to data in `APMessageTemplate`.
* `params` -> `String`, json object string that replace template variable eg. `{"kode":"918"}`.
* `sandBox` -> `Boolean`, default `false`, set `true` if you want to store data only.

### Sending Message
```swift
let sender: APMessageSender
let recipient = "628123456789"
let template: APMessageTemplate
let params = [
    "kode": "abc123"
]

let send = APMessage(directTemplateWith: sender,
                    recipient: recipient,
                    template: template,
                    parameters: params,
                    messageType: .sms,
                    sandbox: false)
send?.sendInBackground({ (log, error) in
    if let e = error as NSError? {
        // handle exception that happen
        return
    }
    
    // message sent, show succeed message
})
```

## Send Template BroadCast
### Properties 

* `sender` -> `String`, sender number, refer to data in `MessageSender`.
* `group` -> `String`, group name, refer to data in `MessageRecipient`.
* `templateId` -> `String`, objectId, refer to data in `MessageTemplate`.
* `sandBox` -> `Boolean`, default `false`, set `true` if you want to store data only.

### Sending Message
```swift
let sender: APMessageSender
let template: APMessageTemplate
let params = [
    "kode": "abc123"
]
let send = APMessageBroadcast(templateWith: sender,
                            template: template,
                            group: "IT",
                            messageType: .sms,
                            sandbox: false)
send?.sendInBackground({ (log, error) in
    if let e = error as NSError? {
        // handle exception that happen
        return
    }
    
    // message sent, show succeed message
})
```