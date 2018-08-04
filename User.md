# Managing User

Apigo provide a specialized bucket User that automatically handles much of the functionality required for user management. With this bucket, you’ll be able to manage user account functionality in your app.

## Signing Up

The first thing your app will do is probably ask the user to sign up. The following code illustrates a typical sign up:

```swift
// create new instance of User
let user = MFUser()

// set default field
user.username = "user.one"
user.password = "user1234"
user.email = "user.one@mesosfer.com"

// set custom field
user["dateOfBirth"] = Date()
user["height"] = 177.5
user["weight"] = 78
user["isMarried"] = true
user["myObject"] = [String:AnyObject]()
user["myArray"] = [[String:AnyObject]]()

// execute register user asynchronous
user.signUpInBackground { (succeed, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // register succeeded
}
```

This call will `asynchronously` create a new user in your Apigo App. Before it starts, the call will checks to make sure that the `email` are unique. Also, it also securely hashes the `password` in the cloud using bcrypt. We never store passwords in plaintext, nor transmit passwords back to the client in plaintext.

If a register isn’t successful, you should read the `NSError` that is returned. The most likely case is that the `email` has already been taken by another user. You should communicate this to your user clearly, and ask them to try a different `email`.

## Logging In

After you allow users to sign up, you need be able to let them log in to their account in the future. To do this you can use several method for handling action in login process.

After you allow users to register, you need be able to let them login to their account in the future. To do this, you can use the class method `logInWithUsername`.

```swift
MFUser.logInWithUsername(inBackground: "myUsername", password: "myPlainPassword") { (user, error) in
    // check if there is an exception happen
    if let e = error as NSError?
        // handle the exception
        return
    }
    
    // log in succeeded
}
```

## Session

It would be bothersome if the user had to login every time they open your app. You can avoid this by using the cached `current` object.

Whenever you use any `signup` or `login` methods, the user is cached on disk. You can treat this cache as a session, and automatically assume the user is logged in:

```swift
if let user = MFUser.current() {
    // user logged in, open main page
} else {
    // session not found, open login page
}
```

## Log Out

You can clear the current user by logging them out:

```swift
MFUser.logOutInBackground { (error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // log out succeeded
}
```

## Querying

To query for users, you need to use the special user query:

```swift
let query = MFUser.query()
query?.whereKey("gender", equalTo: "female")
query?.findObjectsInBackground { (users, error) in
    // check if there is an exception happen
    if let e = error as NSError? {
        // handle the exception
        return
    }
    
    // query succeeded, users found
}
```

In addition, you can use `getObjectWithId` to get a `MFUser` by id.