Welcome to the OHHTTPStubs wiki!
* [Introduction: Reminder about Swift Closures](#introduction-reminder-about-swift-closures)
* [Simple examples](#simple-examples)
  * [Stub requests with some given NSData](#stub-requests-with-some-given-nsdata)
  * [Stub requests with a file](#stub-requests-with-a-file)
  * [Stub requests with a JSON object](#stub-requests-with-a-json-object)
* [Bad and down network](#bad-and-down-network)
  * [Set request and response time](#set-request-and-response-time)
  * [Using download speed instead of responseTime](#using-download-speed-instead-of-responsetime)
  * [Simulate a down network](#simulate-a-down-network)
* [Advanced Usage and Tips](#advanced-usage-and-tips)
  * [Different responses for each call](#different-responses-for-each-call)
  * [Stack multiple stubs and remove installed stubs](#stack-multiple-stubs-and-remove-installed-stubs)
  * [Name your stubs and log their activation](#name-your-stubs-and-log-their-activation)
  * [Contributors Examples](#contributors-examples)

---

## Introduction: Note about Swift

If you use `OHHTTPStubs` in Swift, you can either use the ObjC API as-is, like `OHHTTPStubs.stubRequestsPassingTest(,withStubResponse:)`, or use the [Swift helper methods](https://github.com/AliSoftware/OHHTTPStubs/blob/master/OHHTTPStubs/Sources/Swift/OHHTTPStubsSwift.swift) provided by the `OHHTTPStubs/Swift` subspec.

I strongly suggest that you use the Swift helper methods, because they provide an API that is more idiomatic to Swift, taking advantage of trailing closures, functions and closures being interchangeable, and function operators.

For example, using the Swift helper methods, you can:

* use `stub(conditionClosure, response: responseClosure)` to create a stub, which is just a wrapper around a call to `OHHTTPStubs.stubRequestsPassingTest(conditionClosure, withStubResponse: responseClosure)`, just shorter.
* take advantage of the trailing closure syntax, by doing `stub({ req in someConditionOnReq }) { req in responseBlockCode }`
* use the `isHost(host)`, `isScheme(scheme)`, etc helpers that generate common closures to be used as the condition closure. You can for example use `stub(isHost("mywebservice.com")) { req in … }` to stub only requests which host match `"mywebservice.com"`. `isHost(host)` returns a closure that returns true if `req.URL?.host == host`.
* combine those to generate more complex condition closures, like `isScheme("http") && isHost("mywebservice.com") && isPath("/foo/bar")`

## Simple examples

### Stub requests with some given NSData

With the code below, only network requests to host `"mywebservice.com"` will be stubbed, and they will return a stubbed response containing the data `"Hello World!"`:

```objc
// Objective-C
[OHHTTPStubs stubRequestsPassingTest:^BOOL(NSURLRequest *request) {
  return [request.URL.host isEqualToString:@"mywebservice.com"];
} withStubResponse:^OHHTTPStubsResponse*(NSURLRequest *request) {
  // Stub all those requests with "Hello World!" string
  NSData* stubData = [@"Hello World!" dataUsingEncoding:NSUTF8StringEncoding];
  return [OHHTTPStubsResponse responseWithData:stubData statusCode:200 headers:nil];
}];
```

```swift
// Swift
stub(isHost("mywebservice.com")) { _ in
  let stubData = "Hello World!".dataUsingEncoding(NSUTF8StringEncoding)
  return OHHTTPStubsResponse(data: stubData!, statusCode:200, headers:nil)
})
```

> _Note: it is not recommended to directly `return YES` in the first block (and thus stub **all** requests), because third-party frameworks & SDKs (like `Crashlytics`, etc) may also send requests on their own and you probably don't want them to receive your own stubbed response (which won't make sense for them anyway)._

### Stub requests with a file

With the code below, the content of a given file in your application bundle will be used as a stub.  
We use the `OHPathForFile` global function provided in `OHPathHelpers.h` as a convenience to easily create the path to the file in the app's bundle.

This is useful if you have added all your fixtures (stubbed responses for your Unit Tests) in your Xcode project and linked them with your Unit Test target.

```objc
// Objective-C
[OHHTTPStubs stubRequestsPassingTest:^BOOL(NSURLRequest *request) {
  return [request.URL.host isEqualToString:@"mywebservice.com"];
} withStubResponse:^OHHTTPStubsResponse*(NSURLRequest *request) {
  // Stub it with our "wsresponse.json" stub file
  return [OHHTTPStubsResponse responseWithFileAtPath:OHPathForFile(@"wsresponse.json",self.class)
          statusCode:200 headers:@{@"Content-Type":@"application/json"}];
}];
```

```swift
// Swift
stub(isHost("mywebservice.com")) { request in
  // Stub it with our "wsresponse.json" stub file
  return OHHTTPStubsResponse(
    fileAtPath: OHPathForFile("wsresponse.json", type(of: self))!,
    statusCode: 200,
    headers: ["Content-Type":@"application/json"]
  )
}
```
_Note: In Swift 2, use `self.dynamicType` instead of the `type(of: self)` Swift 3 syntax._

You may also put all your fixtures in a custom bundle (let's call it `Fixtures.bundle`) and then use the helper functions to get it: `OHPathForFileInBundle(@"wsresponse.json",OHResourceBundle(@"Fixtures", self.class))`.  

> _Note: If you use a lot of fixtures, you may create a convenience macro like `#define fixture(x) OHPathForFileInBundle(@ #x ".json",OHResourceBundle(@"Fixtures", self.class))` so you can then simply use `fixture(wsresponse.json)` in your ObjC code. As Swift does not support macros, there is no real equivalent in Swift._

### Stub requests with a JSON object

As it is common for a lot of WebServices to use the JSON format in their response body, `OHHTTPStubs` comes with a convenience method (defined as a category in `OHHTTPStubs+JSON.h`) to build a response from a JSON object.

> In practice, this convenience method simply use `NSJSONSerialization` to transform the `NSDictionary` or `NSArray` to JSON, and automatically adds the `Content-Type: application/json` header if there is no `Content-Type` header defined.

```objc
// Objective-C
[OHHTTPStubs stubRequestsPassingTest:^BOOL(NSURLRequest *request) {
    return [request.URL.host isEqualToString:@"mywebservice.com"];
} withStubResponse:^OHHTTPStubsResponse*(NSURLRequest *request) {
    NSDictionary* obj = @{ @"key1": @"value1", @"key2": @[@"value2A", @"value2B"] };
    return [OHHTTPStubsResponse responseWithJSONObject:obj statusCode:200 headers:nil];
}];
```

_In the following example, in addition to using shorthand parameter `$0` in the first closure and using a trailing closure for the last parameter, we also use the anonymous parameter `_` as we don't use the `NSURLRequest` parameter in the closure._

```swift
// Swift
// Here we use the anonymous parameter '_' in the second closure (as its NSURLRequest parameter is unused in our code)
stub(isHost("mywebservice.com")) { _ in
  let obj = ["key1":"value1", "key2":["value2A","value2B"]]
  return OHHTTPStubsResponse(JSONObject: obj, statusCode: 200, headers: nil)
}
```

## Bad and down network

### Set request and response time

You can simulate a slow network by setting the `requestTime` and/or `responseTime` properties of your `OHHTTPStubsResponse`.
_This is useful to check that your user interface does not freeze when you have bad network conditions, and that you have all your activity indicators working while waiting for responses._

You may use the commodity chainable setters `responseTime:` and `requestTime:responseTime:` to set those values and easily chain method calls, like we will do in the following examples:

```objc
// Objective-C
[OHHTTPStubs stubRequestsPassingTest:^BOOL(NSURLRequest *request) {
    return [request.URL.host isEqualToString:@"mywebservice.com"];
} withStubResponse:^OHHTTPStubsResponse*(NSURLRequest *request) {
    return [[OHHTTPStubsResponse responseWithJSONObject:someDict statusCode:200 headers:nil]
            requestTime:1.0 responseTime:3.0];
}];
```

```swift
// Swift
stub(isHost("mywebservice.com")) { _ in
  return OHHTTPStubsResponse(JSONObject:someDict, statusCode:200, headers:nil)
    .requestTime(1.0, responseTime: 3.0)
}
```

`OHHTTPStubs` will wait `requestTime` before sending the `NSHTTPURLResponse` headers, and then start sending chunks of the stub data regularly during the period of `responseTime`, to simulate the slow network.

In the end, you will only have the full content of your stub data after `requestTime+responseTime` (time after which the `completion` block or `connectionDidFinishLoading:` delegate method will be called).

> Note: You can specify a **network speed** instead of a `responseTime` by using a negative value. [See below](#using-download-speed-instead-of-responsetime).

### Using download speed instead of responseTime

When building the `OHHTTPStubsResponse` object, you can specify a response time (in seconds) so that the sending of the fake response will be spread over time. This allows you to simulate a slow network for example. ([see "Set request and response time"](#set-request-and-response-time))

If you specify a negative value for the `responseTime` parameter, instead of being interpreted as a time in seconds, it will be interpreted as a download speed in KBytes/s. In that case, the response time will be computed using the length of the response's data to simulate the indicated download speed.

The `OHHTTPStubsResponse` header defines some constants for standard download speeds:

```
OHHTTPStubsDownloadSpeedGPRS   =    -7 =    7 KB/s =    56 kbps
OHHTTPStubsDownloadSpeedEDGE   =   -16 =   16 KB/s =   128 kbps
OHHTTPStubsDownloadSpeed3G     =  -400 =  400 KB/s =  3200 kbps
OHHTTPStubsDownloadSpeed3GPlus =  -900 =  900 KB/s =  7200 kbps
OHHTTPStubsDownloadSpeedWifi   = -1500 = 1500 KB/s = 12000 kbps
```

Example:

```objc
// Objective-C
return [[OHHTTPStubsResponse responseWithData:[NSData data] statusCode:400 headers:nil]
        responseTime:OHHTTPStubsDownloadSpeed3G];
```

```swift
// Swift
return OHHTTPStubsResponse(data:NSData(), statusCode: 400, headers: nil)
  .responseTime(OHHTTPStubsDownloadSpeed3G)
```

### Simulate a down network

You may also return a network error for your stub. For example, you can easily simulate an absence of network connection like this:

```objc
// Objective-C
NSError* notConnectedError = [NSError errorWithDomain:NSURLErrorDomain code:kCFURLErrorNotConnectedToInternet userInfo:nil];
return [OHHTTPStubsResponse responseWithError:notConnectedError];
```

```swift
// Swift
let notConnectedError = NSError(domain:NSURLErrorDomain, code:Int(CFNetworkErrors.CFURLErrorNotConnectedToInternet.rawValue), userInfo:nil)
return OHHTTPStubsResponse(error:notConnectedError)
```

## Advanced Usage and Tips

### Different responses for each call

Remember that the response block is a block so you can do anything you like in there. One useful thing to do could be to return different responses depending on several conditions.

One typical use case for that is to simulate one or multiple failures before finally succeeding.
For example, one could return a failure response for the first 3 times the method is called, then a success the 4th time. Of course, you can imagine whatever other scenario you like, for example returning a network error the first time, then a 404 the next, then a 200.

```objc
// Objective-C
__block NSUInteger callCount = 0;
[OHHTTPStubs stubRequestsPassingTest:^BOOL(NSURLRequest *request) {
   ...
} withStubResponse:^OHHTTPStubsResponse*(NSURLRequest *request) {
  if (++callCount <= 2) {
    // Return an error the first two times
    NSError* notConnectedError = [NSError errorWithDomain:NSURLErrorDomain code:kCFURLErrorNotConnectedToInternet userInfo:nil];
    return [OHHTTPStubsResponse responseWithError:notConnectedError];
  } else {
    // Return actual data afterwards
    NSData* stubData = [@"Hello World!" dataUsingEncoding:NSUTF8StringEncoding];
    return [OHHTTPStubsResponse responseWithData:stubData statusCode:200 headers:nil];
  }
}];
```

```swift
// Swift
var callCounter = 0
stub(…) {
  callCounter += 1
  if callCounter <= 2 {
    let notConnectedError = NSError(domain:NSURLErrorDomain, code:Int(CFNetworkErrors.CFURLErrorNotConnectedToInternet.rawValue), userInfo:nil)
    return OHHTTPStubsResponse(error:notConnectedError)
  } else {
    let stubData = "Hello World!".dataUsingEncoding(NSUTF8StringEncoding)
    return OHHTTPStubsResponse(data: stubData!, statusCode:200, headers:nil)
  }
}
```

### Stack multiple stubs and remove installed stubs

* You can call `stubRequestsPassingTest:withStubResponse:` multiple times. It will just add the stubs in an internal list of stubs.

_This may be useful to install different stubs in various places in your code, or to separate different stubbing conditions more easily. See the `OHHTTPStubsDemo` project for a typical example. This may also be used for a fallback stub, as the first stub being installed will only be called if every other stub fails._

When a network request is performed by the system, the **stubs are tested in the reverse order that they have been added**, the last added stub having priority over the first added ones.
The first stub that returns `YES` for the first parameter of `stubRequestsPassingTest:withStubResponse:` is then used to reply to the request.


* You can then remove any given stub with the `removeStub:` method. This method takes as a parameter the `id<OHHTTPStubsDescriptor>` object returned by `stubRequestsPassingTest:withStubResponse:` (Note: this returned object is already retained by `OHHTTPStubs` while the stub is installed, **so you should keep it in a `weak` variable** so it is properly released from memory once removed).
* You can also remove all stubs at once with the `removeAllStubs` method.

This last one is useful when using `OHHTTPStubs` in your Unit Tests, to remove all installed stubs at the end of each of your test case to avoid stubs installed in one test case to be still installed for the next test case.

```objc
// Objective-C
- (void)tearDown
{
    [OHHTTPStubs removeAllStubs];
    [super tearDown];
}
```

```swift
// Swift
func tearDown() {
  OHHTTPStubs.removeAllStubs()
  super.tearDown()
}
```

### Name your stubs and log their activation

You can add a name of your choice to your stubs. The only purpose of this is to easily identify your stubs for debugging, like when displaying them in the console.

```objc
// Objective-C
__weak id<OHHTTPStubsDescriptor> stub = [OHHTTPStubs stubRequestsPassingTest:… withStubResponse:…];
stub.name = @"Stub for text files";
```

```swift
// Swift
weak var stub = stub(…) { … }
stub.name = "Stub for text files"
```
   
You can even imagine applying the `.name = ...` affectation directly (if you don't need to use the returned `id<OHHTTPStubsDescriptor>` otherwise), for a more concise syntax:

```objc
// Objective-C
[OHHTTPStubs stubRequestsPassingTest:^BOOL(NSURLRequest *request) {
   ...
} withStubResponse:^OHHTTPStubsResponse*(NSURLRequest *request) {
   ...
}].name = @"Stub for text files";
```

```swift
// Swift
stub(…) { _ in
  …
}.name = "Stub for text files"
```

You can then list all the installed stubs using `[OHHTTPStubs allStubs]` (ObjC) / `OHHTTPStubs.allStubs()` (Swift), which returns an array of objects conforming to `OHHTTPStubsDescriptor` so you can display their `name` on the console. This is useful to check that you didn't forget to remove some previous stubs that are still installed for example.

You can also setup a block that gets executed each time a request has been stubbed, using `onStubActivation:` method. This is typically useful to log the stub being used for each request:

```objc
// Objective-C
[OHHTTPStubs onStubActivation:^(NSURLRequest *request, id<OHHTTPStubsDescriptor> stub) {
    NSLog(@"%@ stubbed by %@.", request.URL, stub.name);
}];
```

```swift
// Swift
OHHTTPStubs.onStubActivation() { request, stub in
  println("\(request.URL!) stubbed by \(stub.name).")
}
```

### Contributors Examples

[[This page|Contributors-Examples]] lists other examples provided by contributors who use `OHHTTPStubs` for their projects to give you some idea of how you can use it in more interesting ways.huoshug:OHHTTPStubs.wiki