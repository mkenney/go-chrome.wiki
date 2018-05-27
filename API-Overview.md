The API is laid out match the [Chrme DevTools Protocol Viewer](https://chromedevtools.github.io/devtools-protocol/tot/) documentation. That documentation should be used to reference specific behavior and data. [Standard GoDoc](https://godoc.org/github.com/mkenney/go-chrome) generated documentation is also available and kept updated.

Following the examples of [starting Chrome](https://github.com/mkenney/go-chrome/wiki/Example%3A-chrome.New) and [opening a new tab](https://github.com/mkenney/go-chrome/wiki/Example%3A-chrome.Browser.NewTab), the full DevTools Protocol is available. The API "Domains" are available as methods that return a struct containing the methods available to each domain. For example, to execute the [`Page.captureScreenshot`](https://chromedevtools.github.io/devtools-protocol/tot/Page#method-captureScreenshot) call, simply execute the matching call using your `tab` reference pointer:

```go
resultChan := tab.Page().CaptureScreenshot(
	&page.CaptureScreenshotParams{
		Format:  page.Format.Jpeg,
		Quality: 50,
	},
)
screenshot := <-resultChan
```

Notice that the call returns a channel that will return the results when they become available. This is due to the asyncronous nature of writing messages to a socket and polling for the response and is true of all calls in this API. Because this is consistent across all protocol calls, a more idomatic way of writing code for calls that need to block until a response is available is to receive directly from the channel rather than writing it to a variable:

```go
screenshot := <-tab.Page().CaptureScreenshot(
	&page.CaptureScreenshotParams{
		Format:  page.Format.Jpeg,
		Quality: 50,
	},
)
```

There are some portions of the DevTools Protocol that conflict with idiomatic Go practices, in those cases the naming paridigm has been broken a bit. For example, the protocol data type [`Animation.AnimationEffect`](https://chromedevtools.github.io/devtools-protocol/tot/Animation#type-AnimationEffect) has been renamed to [`animation.Effect`](https://github.com/mkenney/go-chrome/blob/master/tot/cdtp/animation/cdtp.go#L59) to avoid [stutter](https://blog.golang.org/package-names#TOC_3.) in the API. This change has been consistently made across all data types that would cause similar stutter.

All protocol calls that take parameters accept a struct matching the method call with the string `Params` appended and ALL calls return a struct named similarly but with the string `Result` appended. As in the example above, the method [`Page.CaptureScreenshot`](https://github.com/mkenney/go-chrome/blob/master/tot/socket/cdtp.page.go#L102) accepts a pointer to a [`page.CaptureScreenshotParams`](https://github.com/mkenney/go-chrome/blob/master/tot/cdtp/page/command.go#L69) struct and returns a pointer to an [`accessibility.CaptureScreenshotResult`](https://github.com/mkenney/go-chrome/blob/master/tot/cdtp/page/command.go#L91) struct.

Calls that don't have a documented return value like [`Animation.disable`](https://chromedevtools.github.io/devtools-protocol/tot/Animation#method-disable) will still return a [struct with an `Err` property](https://github.com/mkenney/go-chrome/blob/master/tot/cdtp/animation/command.go#L12) containing any errors that occurred while communicating with the chrome websocket or processing the response. All result structs have this `Err` property which implements `error` for application error handling:

```go
if nil != screenshot.Err {
	// handle error case
}
```
