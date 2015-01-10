# Welcome to the Cash wiki!
Below are the methods available when using **Cash**.

## Convenience Methods

### get
Make a GET request with forced cache time in seconds. Leave expiration as nil to use the Cache-Control value from the server.
```swift
get(url: String, expiration: Int?, completionHandler: (NSData!, NSError!) -> Void)
```

### post
Make a POST request with forced cache time in seconds. Uses a Dictionary for the body. Leave expiration as nil to use the Cache-Control value from the server.
```swift
post(url: String, body: Dictionary<String, AnyObject>, expiration: Int?, completionHandler: (NSData!, NSError!) -> Void)
```

### request
Make a request with forced cache time in seconds. Leave expiration as nil to use the Cache-Control value from the server.
```swift
request(method: HTTPMethod, url: String, body: NSData?, expiration: Int?, completionHandler: (NSData!, NSError!) -> Void)
```

## Other Methods

### sendRequest
Make a request with forced cache time in seconds. Leave expiration as nil to use the Cache-Control value from the server.
```swift
sendRequest(request: NSMutableURLRequest, expiration: Int?, completionHandler: (NSData!, NSError!) -> Void)
```

### setHeaders
Sets the specified headers for all requests.
```swift
setHeaders(headers : [String: String])
```

### setBasicAuth
Add a basic auth header to all requests.
```swift
setBasicAuth(username: NSString, password: NSString)
```