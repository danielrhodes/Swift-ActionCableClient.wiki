### Reconnection Strategies

In some scenarios you will want to manipulate the client's approach to reconnecting with the server if the connection flaps.

Several options are available:

1. Exponential Backoff
```swift
self.socket.reconnectionStrategy = .ExponentialBackoff(maxRetries: 30, maxIntervalTime: 10)
```

2. Logarithmic Backoff
```swift
self.socket.reconnectionStrategy = .LogarithmicBackoff(maxRetries: 30, maxIntervalTime: 10)
```

3. Linear
```swift
self.socket.reconnectionStrategy = .Linear(maxRetries: 30, maxIntervalTime: 10)
```

4. None
```swift
self.socket.reconnectionStrategy = .None
```

`maxIntervalTime` in this case is the maximum time interval between requests.

### Reconnect Handler

If you have defined a `reconnectionStrategy`, then you can also be notified when a reconnection is about to occur and cancel this attempt, as shown below:

```swift
self.socket.willReconnect = {

  if (someConditionToNotReconnect) {
     return false 
  }

  return true
}
```