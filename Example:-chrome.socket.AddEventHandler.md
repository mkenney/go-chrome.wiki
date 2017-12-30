```go
import (
	chrome "github.com/mkenney/go-chrome"
    "github.com/mkenney/go-chrome/socket"
    "github.com/mkenney/go-chrome/protocol/page"
)

func main() {
    var err error

    // ... snip ... //

    // Create a function to execute when the page load event fires
    captureScreenshot = func() {
        // ... snip ... //
    }

    // Create an event handler
    results := make(chan interface{})
	loadEventHandler := sock.NewEventHandler("Page.loadEventFired", func(response *sock.Response) {
        // Code here will execute when the event fires
        results <- renderScreenshot()
	})

    // Add the handler to the stack for this tab. Multiple handlers can listen
    // to the same event.
    tab.Socket().AddEventHandler(loadEventHandler)
}
```
